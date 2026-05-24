# DevOps with Docker 2026 - Exercise 3.2

This repository contains my solution for Exercise 3.2: Deployment pipeline to a cloud service.

The project is a simple Python HTTP application deployed to Render through a GitHub Actions pipeline.

## Pipeline

On every push to the `master` branch, GitHub Actions:

1. Checks out the repository.
2. Sets up Docker Buildx.
3. Logs in to Docker Hub using repository secrets.
4. Builds the Docker image.
5. Pushes the image to Docker Hub.
6. Triggers a Render deployment using a deploy hook.

## Deployed Application

https://devopswithdocker-homework-latest.onrender.com

## Docker Image

```txt
superjordi/devopswithdocker-homework:latest
```

## Required Secrets

The GitHub repository needs these Actions secrets:

```txt
DOCKER_USERNAME
DOCKER_PASSWORD
RENDER_DEPLOY_HOOK_URL
```

`DOCKER_PASSWORD` is a Docker Hub access token with read and write access.

`RENDER_DEPLOY_HOOK_URL` is the deploy hook URL from the Render service settings.

## Running Locally

After the GitHub Actions workflow has pushed the image, start the application with:

```bash
docker compose pull
docker compose up -d
```

Check the application:

```bash
curl http://localhost:8080
```

## Self Review

Implemented a GitHub Actions pipeline that builds and pushes the container image to Docker Hub and then triggers a Render redeployment through a deploy hook.
