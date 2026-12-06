# Sugerencias para la solución de problemas

La rúbrica pide **problemas que les pasaron de verdad**. El problema 1 está demostrado en el historial de Git.
Los demás son los que el repositorio deja ver o que es muy probable que hayan tenido: **dejen solo los que
de verdad les ocurrieron**, complétenlos con su evidencia (captura, número de build o commit) y borren el resto.
Si tuvieron otros, agréguenlos con el mismo formato. Se necesitan al menos 5.

---

## 1. La prueba de comunicación falla porque el contenedor no se llama `database`

| | |
|---|---|
| **Síntoma** | El build de Jenkins quedó en rojo en la etapa *Test* con `PRUEBA FALLIDA: database no esta en la red`. |
| **Causa** | En `docker-compose.yml` se cambió `container_name: database` por `basedatos`. La prueba comprueba que en la red `ci-productos_red-proyecto` estén `api-app` y `database`. |
| **Solución** | Volver a `container_name: database`. |
| **Prevención** | No cambiar nombres de servicios o contenedores sin buscar dónde se usan (`grep -rn database`). El pipeline lo detecta en menos de 2 minutos. |
| **Evidencia** | Commit del fallo `7c7a54a`, commit de la corrección `f2aa2bb`, captura del build #__ en rojo y del build #__ en verde. |

## 2. Docker Desktop apagado: `failed to connect to the docker API`

| | |
|---|---|
| **Síntoma** | `docker compose` responde `failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine`. Jenkins (que usa el Docker del equipo) tampoco puede construir. |
| **Causa** | Docker Desktop no estaba iniciado en Windows. |
| **Solución** | Abrir Docker Desktop y esperar a que diga *Engine running*; luego `docker version` debe mostrar *Server*. |
| **Prevención** | Activar "Start Docker Desktop when you sign in". Revisar `docker version` antes de grabar o de probar. |
| **Evidencia** | Captura del error y de `docker version` funcionando. |

## 3. Scripts `.sh` con saltos de línea de Windows (CRLF)

| | |
|---|---|
| **Síntoma** | En Linux (Jenkins o la nube) el script falla con `$'\r': command not found` o `bad interpreter`. |
| **Causa** | Git en Windows convierte LF a CRLF al descargar y bash no entiende el `\r`. |
| **Solución** | `.gitattributes` con `*.sh text eol=lf` y `Jenkinsfile text eol=lf`, y volver a normalizar (`git add --renormalize .`). |
| **Prevención** | Mantener el `.gitattributes`; en VS Code revisar que abajo a la derecha diga `LF`. |
| **Evidencia** | `.gitattributes` agregado en el commit `80d31d5` + captura del error si la tienen. |

## 4. Puerto 8080 ocupado por la API y por Jenkins

| | |
|---|---|
| **Síntoma** | `Bind for 0.0.0.0:8080 failed: port is already allocated`. |
| **Causa** | Jenkins y `api-app` usan el puerto 8080 por defecto. |
| **Solución** | Publicar Jenkins en `8081:8080` (`jenkins/docker-compose.yml`) y la API de CI en `API_PORT=8090`. |
| **Prevención** | Puertos distintos por entorno y `COMPOSE_PROJECT_NAME` propio para CI (`ci-productos`). |
| **Evidencia** | Captura del error y archivo `jenkins/docker-compose.yml`. |

## 5. Jenkins no puede usar Docker dentro de su contenedor

| | |
|---|---|
| **Síntoma** | En la etapa *Build*: `docker: not found` o `permission denied ... /var/run/docker.sock`. |
| **Causa** | La imagen oficial de Jenkins no trae el cliente de Docker y el usuario `jenkins` no tiene permiso sobre el socket. |
| **Solución** | `jenkins/Dockerfile` instala `docker-ce-cli` y `docker-compose-plugin`; el compose monta `/var/run/docker.sock` y corre con `user: root`. |
| **Prevención** | Documentar la imagen de Jenkins en el repositorio en vez de configurarlo a mano. |
| **Evidencia** | Captura del error y del build siguiente en verde. |

## 6. La API arranca antes que PostgreSQL

| | |
|---|---|
| **Síntoma** | La API se cae al iniciar con `Connection refused` o la primera petición responde 500. |
| **Causa** | `depends_on` solo espera a que el contenedor exista, no a que PostgreSQL acepte conexiones. |
| **Solución** | `healthcheck` con `pg_isready` + `condition: service_healthy`, y reintentos en `Program.cs`. La prueba espera hasta 30 × 3 s a que la API responda 200. |
| **Prevención** | Siempre `healthcheck` en las bases de datos. |
| **Evidencia** | Captura de `docker ps` con `(healthy)` o del log con "Intento 1/10: no se pudo conectar". |

## 7. (Entrega 3) Build fallido en la nube y su corrección

Llenen esta ficha con el fallo provocado en GitHub Actions/CircleCI (ver `CHECKLIST_RUBRICA.md`, paso 5).

| | |
|---|---|
| **Síntoma** | ___ |
| **Causa** | ___ |
| **Solución** | ___ |
| **Prevención** | ___ |
| **Evidencia** | Enlace al run fallido ___ y al run corregido ___ |

## 8. (Entrega 3) CircleCI no publica: faltan las credenciales de Docker Hub

| | |
|---|---|
| **Síntoma** | `build-test` en verde, pero el job `publicar` falla en "Comprobar credenciales de Docker Hub": `Faltan DOCKERHUB_USERNAME y/o DOCKERHUB_TOKEN`. |
| **Causa** | Las variables no estaban creadas en *Project Settings → Environment Variables* de CircleCI. |
| **Solución** | Crear un *Personal access token* (Read & Write) en Docker Hub y agregar `DOCKERHUB_USERNAME` y `DOCKERHUB_TOKEN` en CircleCI; *Rerun workflow from failed*. |
| **Prevención** | El job revisa las variables antes de publicar y dice exactamente qué falta. Los secretos nunca van en el repositorio. |
| **Evidencia** | Captura del job en rojo (06/12/2026) y del rerun en verde. |

## 9. (Entrega 3) Docker Hub rechaza el login: `malformed HTTP Authorization header`

| | |
|---|---|
| **Síntoma** | En "Build y push a Docker Hub": `Error response from daemon: Get "https://registry-1.docker.io/v2/": unknown: malformed HTTP Authorization header`. |
| **Causa** | El valor de usuario o token pegado en CircleCI traía caracteres de más (espacio, salto de línea, comillas o el correo en lugar del usuario). |
| **Solución** | Borrar y volver a crear `DOCKERHUB_USERNAME` (`danielholguin19`) y `DOCKERHUB_TOKEN` (token nuevo) en CircleCI, sin espacios ni comillas, y *Rerun workflow from start*. El run del 06/12/2026 23:39 UTC sobre `63f9563` quedó en verde (`build-test` 37 s, `publicar` 44 s). |
| **Prevención** | Después se agregó a `.circleci/config.yml` una limpieza de los valores (`tr -d '[:space:]"'`) antes de `docker login`, y el job imprime el usuario y el largo del token (sin mostrarlo). Además, el primer token quedó visible en una captura y se revocó: nunca mostrar tokens en capturas. |
| **Evidencia** | Captura del error (run de las 23:34 UTC), captura del historial de CircleCI con los dos runs fallidos y el exitoso, e imagen `danielholguin19/api-productos` en Docker Hub. |

## 10. (Entrega 3) Jenkins choca con el stack local: `container name "/database" is already in use`

| | |
|---|---|
| **Síntoma** | Builds #5, #6 y #7 de Jenkins en rojo en la etapa *Test* (menos de 1 s): `Conflict. The container name "/database" is already in use` y `PRUEBA FALLIDA: docker compose up no pudo iniciar los servicios`. |
| **Causa** | Jenkins usa el Docker del mismo equipo. El stack local (`docker compose up` de la entrega 1) estaba corriendo y `docker-compose.yml` fijaba `container_name: database` y `api-app`, que solo pueden existir una vez por equipo. `COMPOSE_PROJECT_NAME` separa redes y volúmenes, pero no los `container_name`. |
| **Solución** | `container_name: ${DB_CONTAINER_NAME:-database}` y `${API_CONTAINER_NAME:-api-app}` en el compose; el `Jenkinsfile` define `ci-database` y `ci-api-app`. En local los nombres no cambian. Probado: la prueba pasa en 19 s con el stack local encendido. |
| **Prevención** | No fijar nombres de contenedor iguales en entornos que comparten el mismo Docker; la prueba de integración busca los contenedores dentro de la red del proyecto de CI. |
| **Evidencia** | Stage View con #5–#7 fallidos, log de consola del #7, commit de la corrección ___ y el build siguiente en verde. |

---

### Otros que pueden aparecer en la entrega 3 (agréguenlos solo si les pasan)
- **CircleCI no corre en la etiqueta**: los jobs necesitan `filters: tags:`; ya está en `.circleci/config.yml`.
- **Los secretos no llegan a un PR desde un fork** en GitHub Actions → el workflow usa valores de prueba por defecto.
- **El webhook de GitHub no llega a Jenkins local** (sin IP pública) → se deja `pollSCM` de respaldo.
