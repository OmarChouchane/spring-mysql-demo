# Spring MySQL Demo - DevOps Milestone

Production-style milestone for a Java Spring Boot service backed by MySQL, containerized with Docker, and deployed to Kubernetes with Helm on Minikube.

## Milestone Scope

- Spring Boot API with JPA and MySQL integration
- Docker multi-stage build for reproducible images
- Docker Compose stack for local container orchestration
- Kubernetes deployment with Helm chart (MySQL + Spring app)
- Persistent storage for MySQL using PersistentVolume and PersistentVolumeClaim

## Technology Stack

- Java 17
- Spring Boot 3.2.0
- Gradle 8.4
- MySQL 8
- Docker and Docker Compose
- Kubernetes (Minikube)
- Helm 3

## Repository Layout

```text
.
|-- src/main/java/com/example/springmysqldemo
|-- src/main/resources/application.properties
|-- Dockerfile
|-- docker-compose.yml
|-- ytchart/
|   |-- Chart.yaml
|   |-- values.yaml
|   `-- templates/
|       |-- _helpers.tpl
|       |-- mysql-deployment.yaml
|       |-- mysql-pv.yaml
|       |-- mysql-pvc.yaml
|       |-- mysql-service.yaml
|       |-- spring-app-deployment.yaml
|       |-- spring-app-service.yaml
|       `-- secrets.yaml
`-- build.gradle
```

## Architecture Diagram

Paste your Kubernetes architecture diagram in this section.

Recommended options:

- Add image file at docs/architecture.png and reference it with:

  ```md
  ![Kubernetes Architecture](docs/architecture.png)
  ```

- Or add Mermaid diagram directly:

  ```mermaid
  flowchart LR
  	User --> LB[Spring App Service LoadBalancer]
  	LB --> App[Spring App Pod]
  	App --> MySQLSvc[MySQL Service ClusterIP]
  	MySQLSvc --> MySQLPod[MySQL Pod]
  	MySQLPod --> PVC[PersistentVolumeClaim]
  	PVC --> PV[PersistentVolume hostPath /data/mysql]
  ```

## Prerequisites

- JDK 17
- Docker Desktop (WSL2 enabled)
- kubectl
- Helm
- Minikube

## Run Options

### 1) Run with Gradle (Local)

Update datasource in src/main/resources/application.properties if needed, then:

```bash
./gradlew bootRun
```

API endpoint example:

```bash
curl "http://localhost:8080/getAmount?sourceCurrency=USD&targetCurrency=EGP"
```

### 2) Run with Docker Compose

Build and start:

```bash
docker compose up -d --build
```

Check status:

```bash
docker ps
```

Stop:

```bash
docker compose down
```

### 3) Run on Kubernetes with Helm (Minikube)

Start Minikube and select context:

```bash
minikube start
kubectl config use-context minikube
```

Create hostPath directory on Minikube node for MySQL PV:

```bash
minikube ssh
sudo mkdir -p /data/mysql
sudo chmod 777 /data/mysql
exit
```

Build and load application image into Minikube:

```bash
docker build -t spring-mysql-demo:latest .
minikube image load spring-mysql-demo:latest
```

Deploy chart:

```bash
helm upgrade --install mychart ./ytchart
```

Verify:

```bash
kubectl get pods,svc,pv,pvc
```

Expose service if needed:

```bash
minikube service mychart-spring-app-service --url
```

## Current Helm Values Notes

- MySQL host path: /data/mysql
- MySQL mount path in container: /var/lib/mysql
- Spring app image: spring-mysql-demo:latest
- Spring app imagePullPolicy: IfNotPresent

## Common Troubleshooting

### ImagePullBackOff for spring-mysql-demo:latest

Cause: image exists locally on Docker Desktop but not in Minikube image cache.

Fix:

```bash
minikube image load spring-mysql-demo:latest
kubectl rollout restart deployment/mychart-spring-app-deployment
kubectl get pods
```

### Port 3306 already allocated (Docker Compose)

Cause: another MySQL container already bound to host port 3306.

Fix:

```bash
docker ps --format "table {{.Names}}\t{{.Ports}}"
docker stop mysql-container && docker rm mysql-container
docker compose up -d
```

### Docker credential helper error in WSL

Error pattern: exec format error with docker-credential-desktop.exe.

Fix: remove credsStore desktop.exe from ~/.docker/config.json in WSL.

## Security Notes

This milestone chart uses development secrets in templates/secrets.yaml (root/root).
Do not use these values in production.

Recommended production actions:

- Move secrets to external secret management
- Use non-root database users
- Add resource requests and limits
- Add readiness and liveness probes
- Pin container image tags and enable image scanning

## Milestone Validation Checklist

- Application container builds successfully
- MySQL data persists via PV and PVC
- Spring app connects to MySQL in Kubernetes
- Service endpoint is reachable
- Helm release upgrades cleanly

## Quick Daily Workflow

```bash
# Start day
minikube start
kubectl config use-context minikube
minikube image load spring-mysql-demo:latest
helm upgrade --install mychart ./ytchart

# End day
minikube stop
```
