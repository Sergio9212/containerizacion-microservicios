# Microservicios integrados — Contenerización (Examen 2)

## Descripción

El presente repositorio corresponde a la **evaluación de contenerización (Examen 2)**, la cual se construye sobre la solución del **Examen 1**: dos APIs REST integradas — **Festivos** (Express.js y MongoDB) y **Calendario laboral** (Spring Boot y PostgreSQL) — expuestas en los puertos **3000** y **8080**, respectivamente.

Los entregables indicados en el enunciado del Examen 1 (`BDFestivos.mjs` y `DDL - Calendario Laboral.sql`) se conservan en la raíz del proyecto. Para el despliegue mediante contenedores, la carga inicial de datos y el esquema relacional se replican mediante los scripts ubicados en el directorio `docker/`.

---

## Requisitos

- **Examen 2 (recomendado):** Docker Desktop instalado y en ejecución.
- **Examen 1 (ejecución local):** Node.js 18 o superior, MongoDB, PostgreSQL, Java 17 y Gradle (incluido mediante *wrapper* en el proyecto).

---

## Despliegue con Docker

Desde el directorio raíz del repositorio, ejecute:

```bash
docker compose build
docker compose up -d
```

La primera ejecución puede requerir un intervalo breve mientras los servicios de bases de datos completan la inicialización.

**Servicios definidos:**

| Servicio | Función |
|----------|---------|
| `mongo` | Base de datos MongoDB con datos iniciales (`docker/mongo-init`) |
| `postgres` | Base de datos PostgreSQL con tablas (`docker/postgres`) |
| `api-festivos` | API de festivos |
| `api-calendario` | API de calendario (cliente HTTP de la API Festivos) |

**Comandos de referencia (documentación de evidencias):**

| Acción | Comando |
|--------|---------|
| Construir imágenes | `docker compose build` |
| Iniciar contenedores en segundo plano | `docker compose up -d` |
| Listar contenedores | `docker compose ps` o `docker ps` |
| Consultar registros | `docker compose logs -f` |
| Detener servicios | `docker compose down` |
| Detener y eliminar volúmenes | `docker compose down -v` |

Tras modificar el código fuente, deberá reconstruir las imágenes y volver a iniciar los contenedores.

---

## Verificación del funcionamiento

Ejemplos de prueba mediante navegador (método GET):

- `http://localhost:3000/api/festivos/listar/2024`
- `http://localhost:8080/api/calendario/festivos/2024`

La operación **POST** sobre `/api/calendario/poblar/{año}` debe realizarse con una herramienta externa (por ejemplo, Postman, Insomnia o la línea de comandos), dado que el navegador no envía solicitudes POST de forma directa desde la barra de direcciones.

---

## Ejecución local sin Docker (Examen 1)

1. Poblar MongoDB: `mongosh BDFestivos.mjs` (ejecutar desde la raíz del repositorio).
2. Ejecutar el script **DDL - Calendario Laboral.sql** en el gestor de PostgreSQL (creación de base de datos y tablas). Ajustar usuario y contraseña en `api-calendario/src/main/resources/application.properties` si difieren de los valores por defecto.
3. API Festivos: `cd api-festivos`, luego `npm install` y `npm start`.
4. API Calendario: `cd api-calendario`, luego `gradlew.bat bootRun` (Windows) o `./gradlew bootRun` (Linux / macOS).

**Endpoints principales:**

- **Festivos:** `GET /api/festivos/verificar/:anio/:mes/:dia`, `GET /api/festivos/listar/:anio`
- **Calendario:** `GET /api/calendario/festivos/{anio}`, `POST /api/calendario/poblar/{anio}`, `GET /api/calendario/{anio}`

---

## Estructura del repositorio

- `api-festivos/` — Aplicación Node.js / Express.
- `api-calendario/` — Aplicación Spring Boot.
- `docker-compose.yml` — Orquestación de servicios.
- `docker/mongo-init`, `docker/postgres` — Inicialización de datos en entorno Docker.

---

**Instituto Tecnológico Metropolitano**  
*Proyecto académico — Arquitectura de microservicios*
