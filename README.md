# Argo CD

This repository contains Argo CD applications and Helm charts for the microservices environment.

## Repository structure

- `argocd/app-of-apps.yaml` - Creates the parent application.
- `argocd/applications/` - Argo CD Application manifests.
- `argocd/applicationsets/` - Argo CD ApplicationSet manifests.
- `charts/` - Helm charts for gateway, orders, and users services.

## Deployment

Apply the app-of-apps manifest to bootstrap the applications:

```bash
kubectl apply -n argocd -f argocd/app-of-apps.yaml
```
