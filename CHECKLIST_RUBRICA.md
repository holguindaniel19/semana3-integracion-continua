# Lista de revisión de requisitos
Estado: "Listo" = el archivo está creado. "Por comprobar" = tú debes ejecutarlo, porque no pude correr Docker ni .NET al crear el proyecto.

| Requisito | Dónde se cumple | Cómo comprobarlo | Estado |
|---|---|---|---|
| API ASP.NET Core .NET 8 en C# | `ApiApp/` | `docker compose up --build` sin errores | Por comprobar |
| CRUD: registrar, listar, buscar por id, eliminar | `ProductosController.cs` | Comandos de la sección 4 del README | Por comprobar |
| Campos Id, Nombre, Descripción, Precio | `Models/Producto.cs` | Respuesta JSON de GET | Listo |
| Datos guardados en PostgreSQL (no en memoria) | `AppDbContext.cs`, `Program.cs` | `SELECT * FROM "Productos";` con docker exec | Por comprobar |
| Dockerfile con imagen oficial y versión fija | `Dockerfile` (sdk:8.0.404, aspnet:8.0.11) | Abrir el archivo; no hay `latest` | Listo |
| PostgreSQL 16 con versión fija, volumen, variables | `docker-compose.yml` (postgres:16.4) | `docker volume ls` | Por comprobar |
| Comunicación por nombre de servicio `database` | `docker-compose.yml` (Host=database) | Logs de api-app y prueba POST + SELECT | Por comprobar |
| Red propia | `red-proyecto` en compose | `docker network inspect` | Por comprobar |
| depends_on y healthcheck | `docker-compose.yml` | `docker ps` muestra `(healthy)` | Por comprobar |
| `docker compose up --build` / `down` | `docker-compose.yml` | Ejecutarlos | Por comprobar |
| .dockerignore, .gitignore, .env, .env.example | raíz del proyecto | `git status` no debe mostrar `.env` | Listo |
| Sin contraseñas en el código | `Program.cs` usa configuración | Buscar la contraseña en `ApiApp/` | Listo |
| GitHub Actions en `.github/workflows/docker-build.yml` | ese archivo | Pestaña "Actions" en GitHub tras el push | Por comprobar |
| README sencillo | `README.md` | Leerlo | Listo |
| Contenido del PDF de evidencias | `EVIDENCIAS.md` | Completar con tus capturas | Pendiente (tus capturas) |

---

# Entrega 3: pasos y estado

No pude ejecutar Docker al preparar estos archivos (Docker Desktop estaba apagado), así que todo lo de esta
tabla está **por comprobar** con un build real.

| # | Criterio (pts) | Dónde se cumple | Lo que falta hacer |
|---|---|---|---|
| 1 | Contenedores y Jenkins (25) | `Jenkinsfile`, `jenkins/` | Reconstruir Jenkins (paso 1) y lograr un build verde disparado por push |
| 2 | 1.er CI en la nube (25) | `.github/workflows/docker-build.yml` | Push, build fallido y corrección (paso 5) |
| 3 | 2.º CI en la nube + publicación (20) | `.circleci/config.yml` | Conectar CircleCI y Docker Hub (pasos 3 y 4) |
| 4 | Comparación (15) | `docs/COMPARACION.md` | Medir tiempos y completar las tablas |
| 5 | CHANGELOG y etiquetas (20) | `CHANGELOG.md` | Subir las etiquetas (paso 6) |
| 6 | Solución de problemas (20) | `docs/SOLUCION_PROBLEMAS.md` | Dejar solo problemas reales (mínimo 5) y su evidencia |
| 7 | Responsabilidades (15) | `docs/RESPONSABILIDADES.md` | Commits de cada integrante con su cuenta y opiniones |
| 8 | Documento final (20) | `docs/DOCUMENTO_FINAL.md` | Capturas, conclusiones, pasar a Word/PDF |
| 9 | Video (40) | `docs/GUION_VIDEO.md` | Grabar y subir como no listado |

## Paso 1. Reconstruir Jenkins (agrega el plugin `timestamper`)
```bash
cd jenkins
docker compose up -d --build
```
La credencial `postgres-credentials` (usuario y contraseña) se conserva en el volumen `jenkins_home`.

## Paso 2. GitHub Actions (opcional: secretos propios)
En GitHub: *Settings → Secrets and variables → Actions → New repository secret*: `POSTGRES_USER` y
`POSTGRES_PASSWORD`. Si no se crean, el workflow usa valores de prueba.

## Paso 3. Docker Hub
1. Crear cuenta en https://hub.docker.com.
2. *Account settings → Personal access tokens → Generate new token* con permiso *Read & Write*. Copiar el token.

## Paso 4. CircleCI
1. Entrar a https://circleci.com con la cuenta de GitHub y elegir el repositorio `semana3-integracion-continua`
   (opción "use the `.circleci/config.yml` in my repo", rama `main`).
2. *Project Settings → Environment Variables*: `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN` (y opcionalmente
   `POSTGRES_USER`, `POSTGRES_PASSWORD`).
3. Hacer un push a `main`: deben correr `build-test` y luego `publicar`.

## Paso 5. Build fallido y su corrección en la nube
Igual que en la entrega 2, pero ahora lo ven los tres servicios. Por ejemplo:
```bash
git checkout -b prueba-fallo
# romper algo a propósito, por ejemplo en tests/test-comunicacion.sh cambiar "201" por "200" en el paso 4
git commit -am "Prueba de fallo en la nube: codigo esperado incorrecto"
git push -u origin prueba-fallo           # abrir un Pull Request hacia main
# GitHub Actions y CircleCI quedan en rojo -> capturas
# corregir, commit "Corregir codigo esperado del POST", push -> quedan en verde -> capturas
# fusionar el PR
```
Llenen la ficha 7 de `docs/SOLUCION_PROBLEMAS.md` con los enlaces a los dos runs.

## Paso 6. Etiquetas de versión
```bash
git push origin v1.0.0 v1.1.0 v1.1.1        # entregas 1 y 2 (ya creadas en local)
# cuando la entrega 3 esté en main y verde:
git tag -a v1.2.0 -m "Entrega 3: CI en la nube (GitHub Actions y CircleCI)"
git push origin v1.2.0                       # CircleCI publica la imagen api-productos:1.2.0
```
Opcional: en GitHub, *Releases → Draft a new release* para cada etiqueta, pegando su sección del CHANGELOG.
