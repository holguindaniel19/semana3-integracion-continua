# Documento final consolidado (borrador)

Base para el documento final (Word/PDF). Reemplacen cada `___`, pongan **capturas propias** donde dice
📷 y redacten con sus palabras.

## Portada
- Título: *Integración continua de una API de productos con Docker, Jenkins, GitHub Actions y CircleCI*
- Integrantes: ___
- Curso: Integración Continua · Docente: ___ · Institución: Politécnico Grancolombiano · Fecha: ___

## Enlaces
| Recurso | Enlace |
|---|---|
| Repositorio | https://github.com/holguindaniel19/semana3-integracion-continua |
| Etiquetas / versiones | https://github.com/holguindaniel19/semana3-integracion-continua/tags |
| GitHub Actions | https://github.com/holguindaniel19/semana3-integracion-continua/actions |
| CircleCI | https://app.circleci.com/pipelines/github/holguindaniel19/semana3-integracion-continua |
| Imagen en Docker Hub | https://hub.docker.com/r/___/api-productos |
| Video de sustentación | ___ |

## 1. Introducción y objetivos
___

## 2. Diagrama del flujo completo

```mermaid
flowchart LR
    Dev[Desarrollador<br/>git push / pull request] --> GH[(GitHub<br/>repositorio)]

    GH -- pollSCM 2 min / webhook --> J[Jenkins local<br/>Jenkinsfile]
    GH -- push / PR --> GA[GitHub Actions<br/>docker-build.yml]
    GH -- push / PR / tag vX.Y.Z --> CC[CircleCI<br/>config.yml]

    subgraph Mismo flujo en los tres
      direction TB
      V[Validar compose y scripts] --> B[Build de imágenes] --> T[Test: api-app ↔ database<br/>POST · GET · SELECT · DELETE]
    end

    J --> V
    GA --> V
    CC --> V

    T -- solo CircleCI, rama main o etiqueta --> P[Publicar imagen]
    P --> DH[(Docker Hub<br/>api-productos)]
    T --> R[Resultado verde / rojo<br/>+ log de pruebas]
```

(Si el editor no muestra Mermaid, péguenlo en https://mermaid.live y exporten la imagen.)

## 3. Plataforma integrada: contenedores y Jenkins
- Los dos contenedores (`api-app` y `database`), red, volumen y healthcheck. 📷 `docker ps`
- Pipeline de Jenkins y mejoras de esta entrega (ver CHANGELOG 1.2.0). 📷 Stage View con disparo automático

## 4. Primer servicio en la nube: GitHub Actions
📷 Historial de runs · 📷 run fallido · 📷 run corregido · 📷 artefacto `resultado-pruebas`

## 5. Segundo servicio en la nube: CircleCI + Docker Hub
📷 Pipeline en CircleCI · 📷 job `publicar` · 📷 etiquetas de la imagen en Docker Hub

## 6. Comparación de herramientas
Copiar las tablas completas de `docs/COMPARACION.md` y la recomendación.

## 7. Historial de cambios
Resumen de `CHANGELOG.md`. 📷 página *Tags* de GitHub.

## 8. Solución de problemas
Copiar los problemas de `docs/SOLUCION_PROBLEMAS.md` con su evidencia.

## 9. Responsabilidades y opiniones
Copiar `docs/RESPONSABILIDADES.md`. 📷 `git shortlog -sne --all`

## 10. Conclusiones
___

## 11. Referencias (APA 7)
Revisen las URL y pongan la fecha en que las consultaron.

- CircleCI. (s. f.). *Configuration reference*. Recuperado el ___ de https://circleci.com/docs/reference/configuration-reference/
- CircleCI. (s. f.). *Pricing*. Recuperado el ___ de https://circleci.com/pricing/
- Docker Inc. (s. f.). *Docker Compose overview*. Recuperado el ___ de https://docs.docker.com/compose/
- Docker Inc. (s. f.). *Docker Hub: Access tokens*. Recuperado el ___ de https://docs.docker.com/security/access-tokens/
- GitHub. (s. f.). *GitHub Actions documentation*. Recuperado el ___ de https://docs.github.com/actions
- GitHub. (s. f.). *About billing for GitHub Actions*. Recuperado el ___ de https://docs.github.com/billing/managing-billing-for-your-products/managing-billing-for-github-actions/about-billing-for-github-actions
- Jenkins Project. (s. f.). *Pipeline syntax*. Recuperado el ___ de https://www.jenkins.io/doc/book/pipeline/syntax/
- Lacan, O. (s. f.). *Keep a Changelog 1.1.0*. Recuperado el ___ de https://keepachangelog.com/es-ES/1.1.0/
- Microsoft. (s. f.). *Containerize a .NET app*. Recuperado el ___ de https://learn.microsoft.com/dotnet/core/docker/build-container
- Preston-Werner, T. (s. f.). *Versionado Semántico 2.0.0*. Recuperado el ___ de https://semver.org/lang/es/
- The PostgreSQL Global Development Group. (s. f.). *PostgreSQL 16 documentation*. Recuperado el ___ de https://www.postgresql.org/docs/16/
