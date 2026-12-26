# Spring Mongo Docker Demo

Aplicación REST de ejemplo construida con **Spring Boot** y **MongoDB**. El proyecto sirve como demo de integración de una API de fabricantes con persistencia en MongoDB, empaquetado con Docker, monitorización con Prometheus/Grafana y despliegue en Kubernetes.

## Stack

| Tecnología | Versión / uso |
|---|---|
| Java | 25 |
| Spring Boot | 4.1.x (`spring-boot-starter-parent`) |
| Spring Data MongoDB | Persistencia de documentos |
| Spring Boot Actuator | Health checks y métricas |
| Micrometer + Prometheus | Exportación de métricas |
| MapStruct | 1.6.3, mapeo entre entidades y DTOs |
| Lombok | Reducción de código boilerplate |
| Maven | 3.9+ (no se incluye wrapper `mvnw`) |
| JUnit 5 / Mockito / AssertJ | Tests unitarios y de integración |
| Testcontainers | 2.x, MongoDB real para los tests de integración |
| Docker / Docker Compose | Imagen de la aplicación y stack local |
| Kubernetes (minikube) | Despliegue de ejemplo |

## Estructura del proyecto

```text
.
├── src/main/java/com/olivar/springbootmongodbdocker
│   ├── SpringbootMongodbDockerApplication.java   # Punto de entrada
│   ├── dao/ManufacturerRepo.java                 # Repositorio Spring Data MongoDB
│   ├── domain/model/Manufacturer.java            # Documento MongoDB
│   ├── service/ManufacturerService.java          # Lógica de negocio
│   └── infrastructure/inboud/rest/core
│       ├── ManufacturerController.java           # API REST /manufacturer
│       ├── dto/                                  # ManufacturerRequest / ManufacturerResponse
│       └── mapper/ManufacturerResponseMapper.java
├── src/main/resources
│   ├── application.yml                           # Configuración de la aplicación
│   └── prometheus.yml                            # Configuración de scrape de Prometheus
├── src/test/java                                 # Tests unitarios (*Test.java)
├── src/test/it                                   # Tests de integración (*IT.java)
├── Dockerfile                                    # Imagen multi-stage de producción
├── DockerfileDev                                 # Imagen del devcontainer
├── docker-compose.yml                            # Stack completo (app + MongoDB + Prometheus + Grafana)
├── compose.yml                                   # Compose usado por el devcontainer
├── deployment.yml / ingress.yml                  # Despliegue y exposición en Kubernetes
└── Jenkinsfile                                   # Pipeline de CI
```

## Requisitos

- **JDK 25** (`java -version` debe mostrar 25).
- **Maven 3.9+** instalado en el sistema.
- **Docker** y **Docker Compose** para los tests de integración, la imagen y el stack completo.
- Opcional: **minikube** y **kubectl** para el despliegue en Kubernetes.

> El proyecto no incluye Maven Wrapper, por lo que los comandos usan `mvn` del sistema.

## Configuración

La configuración principal está en `src/main/resources/application.yml`:

| Propiedad | Valor por defecto |
|---|---|
| `spring.mongodb.uri` | `mongodb://localhost:27017` |
| `spring.mongodb.database` | `elolivar` |
| `server.port` | `8080` |
| `management.endpoints.web.exposure.include` | `*` (todos los endpoints de Actuator) |

### Variables de entorno

`docker-compose.yml` y el despliegue de Kubernetes usan un archivo `.env` con las credenciales de inicialización de MongoDB:

```dotenv
MONGODB_USER=admin
MONGODB_PASSWORD=admin
MONGODB_DATABASE=admin
```

La conexión que usa la aplicación se define en `application.yml`. Para sobreescribirla sin modificar código, utiliza la variable estándar de Spring Boot:

```bash
export SPRING_MONGODB_URI="mongodb://admin:admin@localhost:27017/elolivar?authSource=admin"
```

> Spring Boot 4 usa el prefijo `spring.mongodb.*`; `spring.data.mongodb.*` (Boot 3) ya no se enlaza.

## Puesta en marcha

### Opción 1: ejecución local

1. Arranca MongoDB (la configuración por defecto espera MongoDB en `localhost:27017` sin autenticación):

   ```bash
   docker compose -f compose.yml up -d mongodb
   ```

2. Arranca la aplicación:

   ```bash
   mvn spring-boot:run
   ```

3. La API queda disponible en `http://localhost:8080`.

> La dependencia `spring-boot-docker-compose` permite que Spring Boot levante automáticamente el servicio `mongodb` del archivo `compose.yml` si Docker está disponible.

### Opción 2: stack completo con Docker Compose

Crea el archivo `.env` con las variables indicadas arriba y ejecuta:

```bash
docker compose -f docker-compose.yml up -d --build
```

Servicios, redes y puertos:

| Servicio | Red | Acceso desde el host |
|---|---|---|
| API Spring Boot | `backend` + `monitoring` | http://localhost:8090 (publicado, accesible desde el exterior) |
| Grafana | `monitoring` | http://localhost:3000 (publicado solo en `127.0.0.1`) |
| Prometheus | `monitoring` | interno: `prometheus:9090` (sin publicar) |
| MongoDB | `backend` (interna) | interno: `mongodb:27017` (sin publicar) |

`backend` es una red `internal: true` (sin salida a internet): MongoDB y la app se comunican por ella. Prometheus vive solo en `monitoring` y scrapea la app en `spring-mongo-demo:8080`; Grafana consulta Prometheus por `prometheus:9090`. Ningún otro puerto sale del host.

Para consultar Prometheus sin publicarlo:

```bash
docker compose -f docker-compose.yml exec prometheus wget -qO- 'http://localhost:9090/api/v1/targets'
```

> **Importante:** en el directorio existen `compose.yml` (devcontainer) y `docker-compose.yml` (stack completo). Docker Compose elige `compose.yml` por defecto, así que indica siempre el archivo con `-f docker-compose.yml`.
>
> El servicio `spring-mongo-demo` define `SPRING_MONGODB_URI=mongodb://${MONGODB_USER}:${MONGODB_PASSWORD}@mongodb:27017/${MONGODB_DATABASE}?authSource=admin` para apuntar al contenedor `mongodb` (en local, `application.yml` usa `localhost:27017`).
>
> MongoDB está fijado a `mongo:8.2` en ambos compose (y en los `*IT`). `mongo:latest` (26.04) y `8.0` no arrancan en el kernel del VM de Docker Desktop 7.0.x: `MongoDB cannot start: Linux kernel versions 6.19.0 through 7.0.13 have a known incompatibility` ([SERVER-121912](https://jira.mongodb.org/browse/SERVER-121912)).

### Opción 3: JAR empaquetado

```bash
mvn clean package
java -jar target/springboot-mongodb-docker.jar
```

`mvn clean package` ejecuta también los tests de integración y requiere Docker. Para empaquetar sin tests:

```bash
mvn clean package -DskipTests
```

### Opción 4: devcontainer

Existe una configuración local de devcontainer en `.devcontainer/devcontainer.json` que usa `compose.yml` y `DockerfileDev`. Desde VS Code se puede abrir con **Dev Containers: Reopen in Container**; al crearse ejecuta `mvn clean install -DskipTests`.

> `DockerfileDev` usa `maven:3.9.12-eclipse-temurin-25` (JDK 25), coherente con el `pom.xml`. El servicio `app` monta `/var/run/docker.sock`, así que `mvn test` ejecuta también los `*IT` de Testcontainers dentro del contenedor. En Docker Desktop se añade el grupo `0` y `TESTCONTAINERS_HOST_OVERRIDE=host.docker.internal`; en Linux ajusta el GID del grupo `docker` y añade `extra_hosts: ["host.docker.internal:host-gateway"]`.

## API REST

La URL base es `http://localhost:8080` en local y `http://localhost:8090` con `docker-compose.yml` (único puerto de la API publicado en el host). Dentro de la red de Compose la API queda en `http://spring-mongo-demo:8080`.

| Método | Ruta | Descripción | Cuerpo |
|---|---|---|---|
| `POST` | `/manufacturer` | Crea un fabricante | `{"name": "...", "code": "..."}` |
| `GET` | `/manufacturer` | Devuelve todos los fabricantes | — |

### Crear un fabricante

```bash
curl -X POST http://localhost:8080/manufacturer \
  -H 'Content-Type: application/json' \
  -d '{"name":"Ferrari","code":"F01"}'
```

Respuesta:

```json
{
  "id": "65f1c2a9e4b0a1b2c3d4e5f6",
  "name": "Ferrari",
  "code": "F01"
}
```

### Listar fabricantes

```bash
curl http://localhost:8080/manufacturer
```

Respuesta:

```json
[
  {
    "id": "65f1c2a9e4b0a1b2c3d4e5f6",
    "name": "Ferrari",
    "code": "F01"
  }
]
```

### Actuator

```bash
curl http://localhost:8080/actuator/health
curl http://localhost:8080/actuator/prometheus
```

> Actualmente solo están expuestos `GET /manufacturer` y `POST /manufacturer`. El servicio contiene operaciones de consulta por código y actualización, pero no tienen endpoint REST asociado.

## Tests

```bash
# Todos los tests (unitarios + integración). Requiere Docker para Testcontainers.
mvn test

# Solo el test unitario del controlador
mvn test -Dtest=ManufacturerControllerTest

# Solo un test de integración
mvn test -Dtest=ManufacturerIT
```

- `ManufacturerControllerTest`: test unitario del controlador con MockMvc y Mockito.
- `ManufacturerIT`: test de integración de la API REST contra un MongoDB real levantado con Testcontainers (`mongo:8.2`).
- `SpringMongodbDockerApplicationIT`: test de integración del contexto y la persistencia.

Los tests de integración pueden tardar más la primera vez porque descargan la imagen de MongoDB.

## Observabilidad

- **Actuator**: `http://localhost:8080/actuator` expone todos los endpoints, incluido `/actuator/prometheus`. La app se identifica como `spring.application.name=manufacturer` y todas las métricas llevan la etiqueta `application="manufacturer"`; `http.server.requests` publica histograma (`percentiles-histogram`) para calcular percentiles.
- **Prometheus**: se configura con `src/main/resources/prometheus.yml` y scrapea `/actuator/prometheus` en `spring-mongo-demo:8080`, además de monitorizarse a sí mismo (`job=prometheus`).
- **Alertas**: `src/main/resources/alert-rules.yml` define `HighLatency`: p95 de latencia HTTP > 300 ms durante 1 minuto (`severity=warning`). Se evalúa cada 15 s y se consulta en `http://prometheus:9090/rules` (o `/api/v1/alerts`).
- **Grafana**: `http://localhost:3000` (publicado solo en `127.0.0.1`, `admin/admin` por defecto). El datasource `Prometheus` (`uid=prometheus`, `http://prometheus:9090`, default) y el dashboard `Manufacturer` (peticiones/s, errores 5xx, latencia p95/p99, heap JVM, pausa de GC) se aprovisionan por archivos desde `grafana/provisioning/` y `grafana/dashboards/manufacturer.json` (montados en solo lectura).

> En `prometheus.yml` el target es `spring-mongo-demo:8080`, el nombre del servicio en `docker-compose.yml`. Si ejecutas Prometheus fuera de Compose, cámbialo a `localhost:8080`.
>
> Las imágenes de monitorización están fijadas: `prom/prometheus:v3.9.1` y `grafana/grafana:12.3.2`, ambas con `healthcheck` (Grafana espera a que Prometheus esté sano).

## Imagen Docker

```bash
docker build -t iyustlop/spring-mongo-demo:0.0.2 .
docker run --rm -p 8090:8080 \
  -e SPRING_MONGODB_URI="mongodb://host.docker.internal:27017/elolivar" \
  iyustlop/spring-mongo-demo:0.0.2
```

El `Dockerfile` es multi-stage: compila con Maven y ejecuta el JAR sobre `eclipse-temurin:25-jre-alpine`.

## Kubernetes con minikube

1. Arranca minikube:

   ```bash
   minikube start
   ```

2. Crea el namespace y el ConfigMap con las variables de entorno:

   ```bash
   kubectl create namespace 100-avisos
   kubectl create configmap env-variables --from-env-file=.env -n 100-avisos
   ```

3. Despliega la aplicación:

   ```bash
   kubectl apply -f deployment.yml
   kubectl get pods -n 100-avisos
   ```

4. Expón el servicio:

   ```bash
   minikube service spring-demo-service -n 100-avisos
   ```

   O mediante port-forward:

   ```bash
   kubectl port-forward svc/spring-demo-service 8080:8080 -n 100-avisos
   ```

5. Opcionalmente, activa el Ingress:

   ```bash
   minikube addons enable ingress
   kubectl apply -f ingress.yml
   ```

> `deployment.yml` usa la imagen `iyustlop/spring-mongo-demo:0.0.1`, mientras que `docker-compose.yml` usa `0.0.2`. Construye y publica la etiqueta correspondiente o actualiza el YAML antes de desplegar.

## CI/CD con Jenkins

El `Jenkinsfile` define tres etapas:

1. **Build Maven**: `mvn clean install -DskipTests`.
2. **Build Docker image**: construye `iyustlop/spring-mongo-demo:0.0.1`.
3. **Push image to Docker Hub**: publica la imagen usando la credencial `dockerhub-pwd`.

El pipeline requiere la herramienta Maven configurada en Jenkins con el nombre `maven_3_8_6`.

## Notas

- No hay Maven Wrapper; usa Maven 3.9+ del sistema.
- La compilación requiere JDK 25; otras versiones pueden fallar con Lombok/MapStruct.
- Solo se implementan los endpoints `GET /manufacturer` y `POST /manufacturer`.
- Los datos de MongoDB del stack Compose se persisten en `./mongodb`, y los de Prometheus en `./prometheus_data` (ambos ignorados por Git).

## Agente de OpenCode: `backend-engineer`

`.opencode/` define un agente `backend-engineer` (Java, Spring Boot, Docker y Kubernetes) que
queda seleccionado por defecto gracias a `opencode.json`.

| Archivo | Para qué sirve |
| --- | --- |
| `opencode.json` | Selecciona `backend-engineer` como agente por defecto del proyecto. |
| `.opencode/agents/backend-engineer.md` | System prompt: protocolo de arranque, política de versiones y buenas prácticas. |
| `.opencode/plugins/stack-version-guard/` | Registra el tool `stack_versions` y avisa al agente en la primera sesión. |
| `.opencode/commands/stack-check.md` | `/stack-check`: revisión y actualización manual bajo demanda. |

### Revisión automática de versiones

El plugin consulta Maven Central (Spring Boot) y Adoptium (Java), compara con el `pom.xml` y, si
hay actualizaciones, inyecta el aviso en la primera sesión de nivel superior tras arrancar
OpenCode. Solo avisa cuando hay algo pendiente.

### Política de actualización

- **Parches de Spring Boot** dentro de la misma línea (`4.1.x`): se aplican automáticamente y se
  verifican con `mvn clean compile` y `mvn test`.
- **Minor/major de Spring Boot** y **cambios de Java**: el agente explica el impacto y pide
  confirmación antes de tocar nada.
- **Java** se mantiene en la última LTS (25). Las feature releases (26, 27…) solo se avisan.

### Uso

- Para forzar la revisión en cualquier momento: `/stack-check` (equivale a `stack_versions` con
  `refresh: true`).
- Para desactivar el aviso automático: `OPENCODE_STACK_AUTOUPDATE=0 opencode`.
- Tras editar archivos de `.opencode/`, usa `/reload` si el cambio no se aplica en caliente.

