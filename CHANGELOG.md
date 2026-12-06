# Historial de cambios (CHANGELOG)

Todos los cambios importantes del proyecto se registran en este archivo.
El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y el proyecto usa
[Versionado Semántico](https://semver.org/lang/es/) (`MAYOR.MENOR.PARCHE`):

- **MAYOR**: cambia la API de forma incompatible (rutas, campos o contrato de los endpoints).
- **MENOR**: se agrega funcionalidad sin romper lo anterior (por ejemplo, un pipeline nuevo).
- **PARCHE**: se corrige un error sin agregar funcionalidad.

Cada versión tiene su etiqueta en GitHub (`git tag`), que apunta al commit indicado.

## [Sin publicar]

## [1.2.0] - 2026-12-06 · Entrega 3

### Agregado
- Primer servicio de CI en la nube: **GitHub Actions** (`.github/workflows/docker-build.yml`) construye las
  imágenes y ejecuta la prueba de integración API ↔ PostgreSQL en cada push y pull request; guarda el log de
  pruebas como artefacto.
- Segundo servicio de CI en la nube: **CircleCI** (`.circleci/config.yml`) con el mismo flujo y un job
  `publicar` que sube la imagen de la API a **Docker Hub** (etiquetas `sha`, `latest` y la versión `X.Y.Z`).
- `CHANGELOG.md` y etiquetas de versión en GitHub para las tres entregas.
- Documentación de la entrega 3 en `docs/`: comparación de herramientas, solución de problemas,
  responsabilidades, documento final y guion del video.

### Cambiado
- `Jenkinsfile`: nueva etapa `Validar`; credenciales declaradas una sola vez; `timestamps()`;
  `disableConcurrentBuilds()`; disparo por webhook (`githubPush`) con `pollSCM` de respaldo; el log de las
  pruebas se archiva como artefacto y, si el build falla, se muestran los logs de los contenedores.
- `jenkins/Dockerfile`: se agrega el plugin `timestamper`.
- El workflow de GitHub Actions ahora prueba los dos contenedores (antes solo construía la imagen).

### Corregido
- Jenkins fallaba en la etapa *Test* si el stack local estaba encendido (`container name "/database" is already
  in use`). Los nombres de contenedor ahora se configuran con `DB_CONTAINER_NAME` y `API_CONTAINER_NAME`
  (por defecto `database` y `api-app`); Jenkins usa `ci-database` y `ci-api-app`.
- CircleCI limpia espacios y comillas del usuario y token de Docker Hub antes del `docker login`.

## [1.1.1] - 2026-11-22

### Corregido
- `docker-compose.yml`: el contenedor de PostgreSQL vuelve a llamarse `database`. El cambio a `basedatos`
  (commit `7c7a54a`, hecho a propósito para comprobar que Jenkins detecta fallos) hacía fallar la prueba de
  comunicación. Corregido en el commit `f2aa2bb`.

## [1.1.0] - 2026-11-22 · Entrega 2

### Agregado
- `Jenkinsfile` con las etapas Checkout, Build y Test, y bloque `post` que limpia los contenedores.
- Jenkins en su propio contenedor (`jenkins/Dockerfile`, `jenkins/docker-compose.yml`) con cliente de Docker.
- Prueba de integración `tests/test-comunicacion.sh` (POST, GET, consulta directa en PostgreSQL y DELETE).
- Disparo automático por `pollSCM` (probado en el commit `0215269`).
- `.gitattributes` para que los scripts `.sh` y el `Jenkinsfile` conserven saltos de línea LF.

## [1.0.0] - 2026-11-05 · Entrega 1

### Agregado
- API REST de productos en ASP.NET Core (.NET 8) con registrar, listar, buscar por id y eliminar.
- PostgreSQL 16.4 con volumen `postgres_data`, red `red-proyecto` y `healthcheck`.
- `Dockerfile` multietapa con versiones fijas y `docker-compose.yml` con los dos contenedores.
- Workflow de GitHub Actions que construye la imagen de la API.

[Sin publicar]: https://github.com/holguindaniel19/semana3-integracion-continua/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/holguindaniel19/semana3-integracion-continua/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/holguindaniel19/semana3-integracion-continua/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/holguindaniel19/semana3-integracion-continua/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/holguindaniel19/semana3-integracion-continua/releases/tag/v1.0.0
