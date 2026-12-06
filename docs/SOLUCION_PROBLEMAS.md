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

---

### Otros que pueden aparecer en la entrega 3 (agréguenlos solo si les pasan)
- **CircleCI no publica**: el job `publicar` termina con "Faltan DOCKERHUB_USERNAME y/o DOCKERHUB_TOKEN" → crear un
  *Access Token* en Docker Hub y agregar las dos variables en CircleCI.
- **CircleCI no corre en la etiqueta**: los jobs necesitan `filters: tags:`; ya está en `.circleci/config.yml`.
- **Los secretos no llegan a un PR desde un fork** en GitHub Actions → el workflow usa valores de prueba por defecto.
- **El webhook de GitHub no llega a Jenkins local** (sin IP pública) → se deja `pollSCM` de respaldo.
