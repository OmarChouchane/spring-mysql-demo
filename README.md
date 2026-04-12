# Spring MySQL Service - DevOps Platform Milestone

Production-style DevOps implementation for a containerized Spring Boot microservice with MySQL, deployed on Kubernetes using Helm and operated through a reproducible local platform workflow.

## Project Objective

Deliver a deployable backend service with:

- Consistent build and runtime behavior across environments
- Infrastructure-as-code style deployment through Helm templates
- Stateful data handling with Kubernetes PV/PVC
- Operational runbooks for day-2 troubleshooting and restart flows

## Technology Stack

- Java 17
- Spring Boot 3.2.0
- Gradle 8.4
- MySQL 8
- Docker and Docker Compose
- Kubernetes (Minikube)
- Helm 3

## System Architecture

This project is structured as a microservice-style workload:

- Application service: Spring Boot API (stateless container)
- Data service: MySQL (stateful workload with persistent storage)
- Internal service discovery: Kubernetes ClusterIP service for MySQL
- External access: Kubernetes LoadBalancer service for Spring API
- Release packaging: Helm chart (`ytchart`) with parameterized values

The architecture is compatible with scaling patterns where the application layer scales horizontally while MySQL persistence remains stable via volume claims.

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

<img width="918" height="536" alt="diagram-export-4-12-2026-2_27_19-PM" src="https://github.com/user-attachments/assets/391d0833-9457-48ff-a2b8-93f096e4de01" />

## Deployment Artifacts

- Dockerfile: multi-stage build (`gradle:8.4-jdk17` -> `eclipse-temurin:17-jre-jammy`)
- docker-compose.yml: local multi-container orchestration
- Helm templates:
  - `spring-app-deployment.yaml`
  - `spring-app-service.yaml`
  - `mysql-deployment.yaml`
  - `mysql-service.yaml`
  - `mysql-pv.yaml`
  - `mysql-pvc.yaml`
  - `secrets.yaml`
  - `_helpers.tpl`

## Configuration and Runtime Contracts

- App port: `8080`
- MySQL port: `3306`
- MySQL data mount in container: `/var/lib/mysql`
- Host path used by Minikube PV: `/data/mysql`
- Application image reference: `spring-mysql-demo:latest`

The Spring deployment receives database connection settings through environment variables and Kubernetes secrets.

## Prerequisites

- JDK 17
- Docker Desktop (WSL2 enabled)
- kubectl
- Helm
- Minikube

## Run Options

### 1) Local Runtime (Gradle)

Update datasource in src/main/resources/application.properties if needed, then:

```bash
./gradlew bootRun
```

API endpoint example:

```bash
curl "http://localhost:8080/getAmount?sourceCurrency=USD&targetCurrency=EGP"
```

### 2) Container Runtime (Docker Compose)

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

### 3) Kubernetes Runtime (Helm on Minikube)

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

## Helm Runtime Notes

- MySQL host path: /data/mysql
- MySQL mount path in container: /var/lib/mysql
- Spring app image: spring-mysql-demo:latest
- Spring app imagePullPolicy: IfNotPresent

## Release Workflow

```bash
# 1. Build service image
docker build -t spring-mysql-demo:latest .

# 2. Load image into Minikube runtime
minikube image load spring-mysql-demo:latest

# 3. Apply or upgrade release
helm upgrade --install mychart ./ytchart

# 4. Validate runtime health
kubectl get pods,svc,pv,pvc
```

## Operations Checklist

- Verify image availability in cluster runtime before rollout
- Confirm PV/PVC binding before MySQL startup
- Confirm Spring pod connects to MySQL service DNS
- Validate service exposure and endpoint reachability
- Keep rollout restart command ready for post-image-load refresh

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

### Minikube memory pressure / high vmmem usage

Cause: active Kubernetes workloads and Minikube runtime consume WSL resources.

Operational approach:

```bash
# During active development
minikube start

# After finishing work
minikube stop
```

## Security and Hardening Notes

This milestone chart uses development secrets in templates/secrets.yaml (root/root).
Do not use these values in production.

Recommended production actions:

- Move secrets to external secret management
- Use non-root database users
- Add resource requests and limits
- Add readiness and liveness probes
- Pin container image tags and enable image scanning

## CI/CD Extension (Next Milestone)

Recommended pipeline stages:

1. Build and unit test (`./gradlew test`)
2. Build immutable image tag
3. Container security scan
4. Push to registry
5. Helm deploy (staging)
6. Smoke tests and promotion gate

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
