# Kubernetes deployment

This Helm chart deploys the dashboard API as a hardened Kubernetes Deployment, exposes it with a ClusterIP Service, and can create an Ingress for your cluster's ingress controller. It uses an external PostgreSQL service so you can keep database lifecycle and backups in your existing platform.

## Prerequisites

- Helm 3 and a Kubernetes cluster
- PostgreSQL reachable from the application namespace
- A Keycloak realm configured for the dashboard's public URL
- An ingress controller and TLS secret if you enable Ingress

The container is published as `ghcr.io/kmodexc/banking-dashboard:main` after pushes to `main`. If the GHCR package is private, create an image pull secret and set `image.pullSecrets` in your values file.

## Install

Create the namespace and a Secret containing the database URL. Add `GEMINI_API_KEY` if you use AI classification; it may be omitted otherwise.

```sh
kubectl create namespace banking-dashboard
kubectl create secret generic banking-dashboard \
  --namespace banking-dashboard \
  --from-literal=DATABASE_URL='postgres://USER:PASSWORD@postgres.example:5432/dkb_dashboard' \
  --from-literal=GEMINI_API_KEY='YOUR_GEMINI_API_KEY'
```

Create a `values.yaml` with your realm, client ID, and public hostname:

```yaml
config:
  keycloakIssuer: https://auth.example.com/realms/example
  keycloakClientId: banking-dashboard
  keycloakAudience: banking-dashboard-api
  allowedOrigins: https://dashboard.example.com
  allowedHosts: dashboard.example.com

ingress:
  enabled: true
  className: nginx
  hosts:
    - host: dashboard.example.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: dashboard-tls
      hosts:
        - dashboard.example.com
```

Install or update the release:

```sh
helm upgrade --install banking-dashboard ./deploy/helm/banking-dashboard \
  --namespace banking-dashboard \
  --values values.yaml
```

Check rollout and readiness:

```sh
kubectl rollout status deployment/banking-dashboard -n banking-dashboard
kubectl get pods,service,ingress -n banking-dashboard
```

The chart defaults to one replica and the `main` image tag. For a pinned deployment, set `image.tag` to the published `sha-<7-character SHA>` tag, such as `sha-8c6eb31`, or pin the image by digest. `image.pullSecrets`, resource requests/limits, node selectors, tolerations, and affinity can be configured in the values file. Kubernetes Secrets should be managed by your cluster's secret-management system in production.
