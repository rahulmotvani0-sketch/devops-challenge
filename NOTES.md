# Notes

## Problems I found

- **App (`app/main.py`)**:
  - `GET /api/checks` returned `403` instead of `401` when `API_TOKEN` was missing or invalid, violating the README spec and failing `tests/test_app.py`.
  - `__main__` hardcoded `debug=True`, enabling the Werkzeug debugger if invoked directly.
  - `tests/test_app.py` had no test coverage for `/readyz`.
- **Dockerfile**:
  - Used unpinned `python:latest` (~1GB+) instead of a pinned slim base image.
  - Copied the entire repo (`COPY . .`) before `pip install`, breaking layer caching and leaking `.git`, `tests/`, `k8s/`, and docs into the image (and had no `.dockerignore`).
  - Hardcoded `ENV API_TOKEN=changeme-super-secret` and `ENV FLASK_DEBUG=1` inside the image.
  - Exposed port `5000` instead of `8080`.
  - Ran Flask's dev server in shell form (`CMD python app/main.py`) instead of `gunicorn` in exec form, breaking `SIGTERM` handling and production concurrency.
  - Ran as `root`.
- **CI (`.github/workflows/ci.yml`)**:
  - Workflow file was missing completely.
  - `flake8 app tests` failed on 5 existing lines exceeding 79 characters.
- **Kubernetes (`k8s/`)**:
  - `deployment.yaml` selector (`app: pingboard`) did not match pod template labels (`app: pingboard-api`), preventing Deployment creation.
  - `service.yaml` selector (`app: pingboard-web`) did not match pod labels (`app: pingboard`), leaving `Endpoints` empty.
  - `containerPort` and `service.yaml` `targetPort` were `5000` while the app listens on `8080`.
  - `imagePullPolicy: Always` with `:latest` fails on local `kind`/`minikube` clusters without a registry.
  - `API_TOKEN` was hardcoded in plain text in `deployment.yaml` instead of referencing a Kubernetes `Secret`.
  - `livenessProbe` hit `/health` (404) on port `5000` with `initialDelaySeconds: 1`, `periodSeconds: 2`, `failureThreshold: 1`, causing immediate `CrashLoopBackOff`.
  - Missing `readinessProbe` for `/readyz` despite `STARTUP_DELAY_SECONDS=10`.
  - Missing `resources` (requests/limits) and pod/container `securityContext`.

## What I changed and why

- **App & Tests**: Fixed `/api/checks` to return `401`, gated `debug` mode in `__main__` behind `FLASK_DEBUG`, wrapped long lines to satisfy default `flake8` (79 chars), and added `/readyz` unit tests (`503` during startup delay, `200` after).
- **Container**: Switched to `python:3.12-slim`, added `.dockerignore`, installed `requirements.txt` before copying `app/`, created non-root user `appuser` (UID `10001`), removed hardcoded `API_TOKEN` and `FLASK_DEBUG`, set `EXPOSE 8080`, and used `exec gunicorn --preload` on `0.0.0.0:${PORT:-8080}` so `SIGTERM` reaches Gunicorn directly and `STARTED_AT` is shared across workers.
- **CI**: Added `.github/workflows/ci.yml` running on `push` and `pull_request` (`main`, `solution`) with `flake8 app tests`, `pytest -v`, `kubectl apply --dry-run=client --validate=false -f k8s/`, `docker build`, Trivy vulnerability scanning (`CRITICAL,HIGH`), and a live container smoke test (`/healthz`, `401` unauthenticated, `200` authenticated).
- **Kubernetes**:
  - Unified labels/selectors on `app: pingboard`, aligned ports on `8080` (`http`), switched image to `pingboard:0.1.0` with `imagePullPolicy: IfNotPresent`, and set `replicas: 2`.
  - Moved `API_TOKEN` to `secretKeyRef` (`pingboard-secret` / `API_TOKEN`) instead of committing a secret manifest.
  - Fixed `livenessProbe` (`/healthz`, `initialDelaySeconds: 5`, `periodSeconds: 10`, `failureThreshold: 3`) and added `readinessProbe` (`/readyz`, `initialDelaySeconds: 2`, `periodSeconds: 3`, `failureThreshold: 5`).
  - Added CPU/memory requests & limits, non-root `securityContext` (`readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, `drop: ["ALL"]`, `seccompProfile: RuntimeDefault`), and an `emptyDir` `/tmp` mount for Gunicorn.

## How I verified it

- **Lint & Unit Tests**:
  - `.venv/bin/flake8 app tests` -> passed (0 errors).
  - `.venv/bin/pytest -v` -> `7 passed in 0.15s`.
  - `kubectl apply --dry-run=client --validate=false -f k8s/` -> `deployment.apps/pingboard configured (dry run)`, `service/pingboard configured (dry run)`.
- **Docker**:
  - `docker build -t pingboard:0.1.0 .` -> succeeded (`pingboard:0.1.0`, `210MB`).
  - `docker run -d -p 18080:8080 -e API_TOKEN=verify-token -e APP_VERSION=0.1.0 -e APP_ENV=test pingboard:0.1.0`
  - `docker exec <cid> id` -> `uid=10001(appuser) gid=10001(appgroup)`
  - `/healthz` -> `{"status":"ok"}`; `/` -> `{"env":"test","name":"pingboard","version":"0.1.0"}`; `/readyz` -> `{"status":"ready"}`; `/api/checks` -> `401` without token, `200` with Bearer token.
- **Kubernetes (`kind` v1.31.0)**:
  ```bash
  kind create cluster --name pingboard-test
  kind load docker-image pingboard:0.1.0 --name pingboard-test
  kubectl create secret generic pingboard-secret --from-literal=API_TOKEN=<token>
  kubectl apply -f k8s/
  kubectl rollout status deploy/pingboard --timeout=120s
  ```
  - `kubectl get pods,svc,endpoints -l app=pingboard`: both pods `1/1 Running` with `0` restarts; `endpoints/pingboard` populated (`10.244.0.4:8080,10.244.0.5:8080`).
  - `kubectl port-forward svc/pingboard 8080:80`: `/healthz` (`200`), `/readyz` (`200`), `/` (`200`), `/api/checks` (`401` unauthenticated, `200` with Bearer token).

## What I left out, and what I would do next

- **Left out**: Optional stretch items not chosen (HPA, Kustomize/Helm, `/metrics`), Ingress/NetworkPolicy, and pinning `requirements.txt` exact versions (left unpinned to avoid changing existing dependency specs beyond scope; a production repo should use `pip-compile` or a lockfile).
- **Next**: Add `NetworkPolicy` and `PodDisruptionBudget`, pin dependency hashes, and publish images to a registry (e.g. GHCR) with Trivy scanning and cosign signing in CI.

## Tools and time

- **Time spent**: ~1 hour.
- **Tools used**: Antigravity AI coding assistant (used to audit the repo, implement fixes, write CI/K8s configs, and run local Docker/`kind` verification), Docker, `kind`, `kubectl`, `pytest`, `flake8`.
