# KubernetesSubmissions — Configuration Repository

GitOps Kubernetes configurations (Kustomize `base/` + `overlays/`) for the DevOps with Kubernetes 2026 project (Exercise 4.10).

- **Code repository:** https://github.com/milaneuh/KubernetesSubmissions
- **Production overlay:** `overlays/prod` (namespace `project`, updated by tagged pushes)
- **Staging overlay:** `overlays/staging` (namespace `staging`, updated by `main` pushes; broadcaster log-only, DB backups disabled)
