# Installation and Deployment

The full, current instructions are in the README and are followed as written: **[README — Installation](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/README.md#installation)**.

| Topic | Link |
| --- | --- |
| System requirements | [README#system-requirements](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/README.md#system-requirements) |
| Run with Docker (PostgreSQL included) — `docker compose up --build` | [README#run-with-docker-postgresql-included](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/README.md#run-with-docker-postgresql-included) |
| Build and run the image alone | [README#build-and-run-the-image-alone](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/README.md#build-and-run-the-image-alone) |
| Environment variables | [README#environment-variables](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/README.md#environment-variables) |
| Deploy to Render (blueprint) | [README#deploy-to-render](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/README.md#deploy-to-render) |
| Local development without Docker | [README#local-development-without-docker](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/README.md#local-development-without-docker) |
| Tests | [README#tests](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/README.md#tests) |

## Files

| File | Purpose |
| --- | --- |
| [Dockerfile](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/Dockerfile) | Multi-stage build: React build stage, then Python image with gunicorn serving Django and the built frontend |
| [docker-compose.yml](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/docker-compose.yml) | Local stack: app + PostgreSQL 17 |
| [.dockerignore](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/.dockerignore) | Files kept out of the image |
| [render.yaml](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/render.yaml) | Render blueprint: web service (Docker) + PostgreSQL, generated secret key and admin password |
| [requirements.txt](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/requirements.txt) | Python dependencies (pinned) |
| [frontend/package.json](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/frontend/package.json) | Frontend dependencies and scripts |
| [config/settings.py](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/config/settings.py) | Reads `DJANGO_SECRET_KEY`, `DJANGO_DEBUG`, `DJANGO_ALLOWED_HOSTS`, `DATABASE_URL`, … from the environment |

## Deployment status

| | |
| --- | --- |
| URL | https://local-craft-guide.onrender.com |
| Dockerized | Yes |
| Hosting | Render free tier: web service (Docker) + PostgreSQL |
| Known issues | First request after inactivity takes up to a minute; photos are stored in the database (size limit of the free database); category moderation only in the Django admin. See [milestone-review.md §6](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/main/docs/milestone-review.md#6-deployment-status). |
