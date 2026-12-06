# Guion de la sustentación (máximo 5 minutos)

Requisito: un cambio en el código dispara **Jenkins, GitHub Actions y CircleCI**; se ven el build, las pruebas y el
resultado; **cada integrante aparece** explicando su parte. Suban el video a YouTube como *No listado* (o a
OneDrive con acceso para el docente) y pongan el enlace en el documento final.

**Antes de grabar:** Docker Desktop encendido, Jenkins en http://localhost:8081, y abiertas en pestañas: el job de
Jenkins, la pestaña *Actions* de GitHub, el proyecto en CircleCI y el repositorio en Docker Hub.

| Tiempo | Quién | Qué se muestra |
|---|---|---|
| 0:00 – 0:30 | Integrante 1 | Presentación del equipo y del proyecto; diagrama del flujo completo. |
| 0:30 – 1:15 | Integrante 1 | `docker compose up`, `docker ps` con los dos contenedores y una petición a la API. |
| 1:15 – 1:45 | Integrante 2 | Se hace un cambio pequeño (por ejemplo, el mensaje de la ruta `/` en `Program.cs`), commit y `git push`. |
| 1:45 – 2:45 | Integrante 1 | Jenkins se dispara solo: etapas Checkout → Validar → Build → Test en verde y log de pruebas. |
| 2:45 – 3:45 | Integrante 2 | GitHub Actions y CircleCI corriendo el mismo commit; el job `publicar` y la imagen nueva en Docker Hub. |
| 3:45 – 4:30 | Integrante 3 | CHANGELOG, etiquetas en GitHub, el build fallido y su corrección, y la tabla de tiempos. |
| 4:30 – 5:00 | Todos | Recomendación final y opinión breve de cada uno. |

Consejo: como Jenkins revisa GitHub cada ~2 minutos, mientras tanto muestren GitHub Actions y vuelvan a
Jenkins. Si se pasan de tiempo, editen las esperas del video.
