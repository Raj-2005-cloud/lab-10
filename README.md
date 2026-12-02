# Cloud-Native CI/CD Pipeline Lab (`order-service`)

End-to-end CI/CD pipeline for a stateless Spring Boot microservice (`order-service`) built with Java 17, Apache Maven, multi-stage Docker, GitHub Actions, GitHub Container Registry (`ghcr.io`), and Kubernetes (`k3d`).

## Repository Structure

```text
.
├── .devcontainer/
│   └── devcontainer.json          # Java 17, Docker-in-Docker, kubectl, and k3d environment
├── .github/
│   └── workflows/
│       └── ci-cd.yml              # 3-stage GitHub Actions pipeline (test -> build/push -> k3d deploy)
├── k8s/
│   └── deployment.yaml            # Kubernetes Deployment (2 replicas, probes) & NodePort Service
├── src/
│   ├── main/java/com/cloudlab/app/
│   │   └── OrderApplication.java  # REST endpoints: /api/v1/status and /healthz
│   └── test/java/com/cloudlab/app/
│       └── OrderApplicationTest.java
├── .dockerignore
├── Dockerfile                     # Multi-stage Maven builder + non-root Eclipse Temurin JRE runtime
└── pom.xml                        # Spring Boot 3.2.5 / Java 17 build descriptor
```

## Application Endpoints

- `GET /api/v1/status` — Returns JSON with `service` (`order-service`), `status` (`OPERATIONAL`), and `version` (from `APP_VERSION`, defaulting to `1.0.0-local`).
- `GET /healthz` — Returns `{"probe":"READY"}` for Kubernetes readiness and liveness checks.

## CI/CD Pipeline Architecture

Defined in `.github/workflows/ci-cd.yml` on pushes and pull requests to `main`:

1. **`unit-test`**: Runs `mvn -B clean test` with JDK 17 (`temurin`) and Maven caching as the quality gate.
2. **`build-and-push`** (only on `push` to `main` after `unit-test`): Builds the multi-stage Docker image and pushes it to `ghcr.io/<owner>/<repo>:<short-sha>`.
3. **`deploy-k3d`** (after `build-and-push`): Provisions an ephemeral `k3d` cluster (`cicd-lab`), injects the SHA-tagged image and `APP_VERSION` into `k8s/deployment.yaml`, waits for `kubectl rollout status deployment/order-service --timeout=90s`, and runs an HTTP smoke test against `http://localhost:8081/api/v1/status`.

## Local & Codespaces Usage

### 1. Run Unit Tests

```bash
mvn -B clean test
```

### 2. Build and Verify Multi-Stage Container

```bash
docker build -t order-service:1.0.0-local .
docker run -d --name test-order -p 8080:8080 -e APP_VERSION=1.0.0-local order-service:1.0.0-local
curl -s http://localhost:8080/api/v1/status
docker exec test-order whoami   # Expected: appuser
docker rm -f test-order
```

### 3. Deploy & Test Rollback in `k3d`

```bash
k3d cluster create local-cicd -p "8081:30080@server:0" --wait
k3d image import order-service:1.0.0-local -c local-cicd

sed -e "s|IMAGE_PLACEHOLDER|order-service:1.0.0-local|g" \
    -e "s|VERSION_PLACEHOLDER|1.0.0-local|g" k8s/deployment.yaml | kubectl apply -f -

kubectl rollout status deployment/order-service
curl -s http://localhost:8081/api/v1/status
```

To simulate a failed rollout and recover with zero downtime:

```bash
kubectl set image deployment/order-service order-service=order-service:broken-tag
kubectl rollout undo deployment/order-service
kubectl describe deploy order-service
kubectl rollout history deploy/order-service
```
