# Argo CD

This repository contains Argo CD applications and Helm charts for the microservices environment.

## Repository structure

- `argocd/app-of-apps.yaml` - Creates the parent application.
- `argocd/applications/` - Argo CD Application manifests.
- `argocd/applicationsets/` - Argo CD ApplicationSet manifests.
- `charts/` - Helm charts for gateway, orders, and users services.

## Prerequisites

- An Argo CD instance installed in the `argocd` namespace.
- The repository URL and `main` branch are available to Argo CD.
- For the ApplicationSet, registered target clusters must have an `environment` label set to `dev` or `prod`.

## Deploy the app-of-apps pattern

The app-of-apps manifest creates a parent application named `microservices`. The parent monitors `argocd/applications/` and creates one Argo CD Application for each manifest in that directory.

1. Confirm the Argo CD namespace exists:

```bash
kubectl get namespace argocd
```

2. Apply the parent application:

```bash
kubectl apply -n argocd -f argocd/app-of-apps.yaml
```

3. Verify the parent and child applications:

```bash
kubectl get applications -n argocd
```

The child applications are `gateway`, `orders`, and `users`. Argo CD automatically deploys them to the `microservices` namespace.

## Deploy with an ApplicationSet

The ApplicationSet creates applications for every combination of a registered cluster and a service. It uses the cluster `environment` label and the gateway, users, and orders chart paths.

1. Label each target cluster for an environment:

```bash
argocd cluster set <cluster-name> --label environment=dev
argocd cluster set <cluster-name> --label environment=prod
```

2. Apply the ApplicationSet:

```bash
kubectl apply -n argocd -f argocd/applicationsets/microservices.yaml
```

3. Verify the generated applications:

```bash
kubectl get applicationsets -n argocd
kubectl get applications -n argocd
```

The resulting application names use the pattern `<serviceName>-<environment>`, for example `gateway-dev` or `orders-prod`.
