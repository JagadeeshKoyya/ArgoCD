# BusyBox microservices Helm charts

This workspace contains three standalone Helm charts:

- `charts/gateway`
- `charts/users`
- `charts/orders`

## Install the services

```powershell
helm upgrade --install gateway .\charts\gateway
helm upgrade --install users .\charts\users
helm upgrade --install orders .\charts\orders
```

The services listen on ports 8080, 8081, and 8082 internally and expose port 80 through Kubernetes Services.

## Deploy across two clusters

The ApplicationSet in `argocd/applicationsets/microservices.yaml` uses an Argo CD matrix generator:

- Cluster generator: selects registered clusters labeled `environment=dev` or `environment=prod`
- List generator: selects gateway, users, and orders Helm charts

It creates six Applications: three microservices across each of the two clusters.

Register the clusters in Argo CD and add the required label to each cluster secret:

```powershell
argocd cluster add <dev-kube-context> --name dev-cluster --label environment=dev
argocd cluster add <prod-kube-context> --name prod-cluster --label environment=prod
```

For clusters already registered, label the Argo CD cluster Secret:

```yaml
metadata:
  labels:
    environment: dev
```

## Apply the App-of-Apps

Replace `REPLACE_WITH_REPOSITORY_URL` in `argocd/app-of-apps.yaml`, then apply it:

```powershell
kubectl apply -f .\argocd\app-of-apps.yaml
```

The root App-of-Apps reads `argocd/applications`, which contains one child Application for each Helm chart:

- `gateway` from `charts/gateway`
- `users` from `charts/users`
- `orders` from `charts/orders`
