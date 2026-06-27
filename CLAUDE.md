# GitOps Platform with ArgoCD — Project Memory

This file guides AI agents on build, test, and style requirements for the GitOps application repo.

## 💻 Development Commands

- **Build Image**: `docker build -t ghcr.io/thanhtamsys/gitops-app:latest .`
- **ArgoCD CLI Operations**:
  - Sync App: `argocd app sync flask-app`
  - Get Status: `argocd app get flask-app`

## 🧪 Testing and Validation

- **Verify Synchronization status**: Check ArgoCD UI or CLI to ensure Git repo matches cluster state with no Sync drifts.
- **Port Forward Target Service**: `kubectl port-forward svc/flask-service 8080:8080 -n app`

## 🛠️ Code Style Guidelines

- **Image Tags**: Never hardcode `latest` in production manifests. Use git commit SHA tags updated dynamically by the CI pipeline.
- **Health check route**: Always map `/healthz` as target liveness/readiness probe path.
