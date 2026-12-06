# Comparación: Jenkins vs. GitHub Actions vs. CircleCI

Las tres herramientas ejecutan **el mismo flujo** sobre el mismo commit: validar la configuración, construir
las imágenes y correr `tests/test-comunicacion.sh` (levanta `api-app` y `database`, hace POST/GET/DELETE y
consulta PostgreSQL). Así la comparación es justa.

> Los tiempos de la tabla 1 se llenan con **sus propias mediciones**. No usen cifras de internet.

## 1. Tiempos medidos

**Cómo medir:** hagan 3 builds del mismo commit en cada herramienta (por ejemplo con un commit que solo cambie
el README) y anoten la duración que muestra cada plataforma. Separen el primer build (sin caché) de los
siguientes. Tomen captura de cada pantalla de historial.

| Medición | Jenkins (local) | GitHub Actions | CircleCI |
|---|---|---|---|
| Dónde se lee la duración | Stage View del job | Pestaña *Actions* → run | *Pipelines* → workflow |
| Tiempo desde el push hasta que empieza el build | ___ s (pollSCM ≤ 2 min) | ___ s | ___ s |
| Build 1 (sin caché) | ___ | ___ | ___ |
| Build 2 | ___ | ___ | ___ |
| Build 3 | ___ | ___ | ___ |
| **Promedio builds 2 y 3** | ___ | ___ | ___ |
| Etapa más lenta | ___ | ___ | ___ |
| Duración del job `publicar` (Docker Hub) | — | — | ___ |

## 2. Costos

Revisen las páginas de precios el día que entreguen y anoten la fecha de consulta (van en las referencias).

| | Jenkins | GitHub Actions | CircleCI |
|---|---|---|---|
| Licencia | Software libre (MIT), gratis | Servicio de GitHub | Servicio de CircleCI |
| Plan usado | Autohospedado en su PC con Docker | Gratis (repositorio público) | Plan *Free* |
| Límite del plan gratis | El de su hardware | Minutos ilimitados en runners estándar para repos públicos; cuota mensual de minutos para repos privados | Cuota mensual de créditos; cada minuto consume créditos según el tipo de máquina |
| Costo real en este proyecto | $0 en dinero; usa CPU, RAM y disco de su equipo y el equipo debe estar encendido | $0 | $0 (consumo: ___ créditos de ___ disponibles, ver *Plan → Usage*) |
| Costo si el proyecto creciera | Servidor propio o VM en la nube + tiempo de mantenimiento | Minutos extra o runners más grandes | Créditos extra o plan de pago |

## 3. Configuración

| | Jenkins | GitHub Actions | CircleCI |
|---|---|---|---|
| Archivo | `Jenkinsfile` (Groovy declarativo) | `.github/workflows/docker-build.yml` (YAML) | `.circleci/config.yml` (YAML) |
| Líneas del archivo | ___ (`wc -l Jenkinsfile`) | ___ | ___ |
| Infraestructura extra | Contenedor de Jenkins, plugins, socket de Docker | Ninguna | Ninguna (cuenta enlazada a GitHub) |
| Dónde van los secretos | *Credentials* de Jenkins (`postgres-credentials`) | *Settings → Secrets and variables → Actions* | *Project Settings → Environment Variables* |
| Disparo | `githubPush` (webhook) + `pollSCM` cada 2 min | Automático en push y PR | Automático en push y PR |
| Tiempo que tardamos en dejarlo funcionando | ___ | ___ | ___ |
| Publicación de la imagen | No | No | Sí, Docker Hub |
| Ventaja principal | Control total, corre sin internet, sin límites de minutos | Integrado al repositorio, cero instalación | Separa jobs con facilidad, buena vista de pasos y artefactos |
| Desventaja principal | Hay que instalarlo, actualizarlo y dejar el equipo encendido; el webhook no llega a un PC sin IP pública | Atado a GitHub | Otra cuenta más; el plan gratis tiene cuota de créditos |

## 4. Recomendación para nuestro proyecto

Completen con su decisión y justifíquenla con los datos de las tablas. Ejemplo de estructura:

> Para este proyecto recomendamos **___** porque (1) tiempo promedio de ___ frente a ___ de las otras,
> (2) costo ___, (3) configuración ___. Jenkins lo dejaríamos para ___ (por ejemplo, cuando haya un servidor
> propio o el código no pueda salir de la red de la empresa).
