# Financial Advisor Agent - Helm Charts

This repository contains Helm charts for deploying the Financial Advisor Agent application to Kubernetes.

## Repository Structure

```
financial-advisor-agent-charts/
├── charts/
│   ├── backend/              # Backend API chart (FastAPI + LangChain)
│   │   ├── Chart.yaml
│   │   ├── values.yaml
│   │   └── templates/
│   └── frontend/             # Frontend UI chart (React + Vite)
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
├── umbrella/                 # Umbrella chart to deploy both together
│   ├── Chart.yaml
│   └── values.yaml
├── environments/             # Environment-specific configurations
│   ├── dev/
│   │   ├── values-backend.yaml
│   │   └── values-frontend.yaml
│   ├── staging/
│   └── prod/
│       ├── values-backend.yaml
│       └── values-frontend.yaml
├── SECRETS.md               # Secrets management guide
└── README.md                # This file
```

## Prerequisites

- Kubernetes cluster (1.24+)
- Helm 3.8+
- kubectl configured to access your cluster
- Docker images built and pushed to a container registry

## Quick Start

### Build Docker Images

#### Backend

```bash
cd /path/to/financial-advisor-agent
docker build -t your-registry.io/financial-advisor-agent:latest .
docker push your-registry.io/financial-advisor-agent:latest
```

#### Frontend

```bash
cd /path/to/financial-advisor-agent-ui
docker build -t your-registry.io/financial-advisor-agent-ui:latest .
docker push your-registry.io/financial-advisor-agent-ui:latest
```

### Install for Development

```bash
# Create namespace
kubectl create namespace dev

# Install with umbrella chart
helm install financial-advisor ./umbrella \
  --namespace dev \
  --values environments/dev/values-backend.yaml \
  --values environments/dev/values-frontend.yaml

# Wait for deployment
kubectl wait --for=condition=available --timeout=300s \
  deployment/financial-advisor-backend \
  deployment/financial-advisor-frontend \
  -n dev
```

### Install for Production

```bash
# Create namespace
kubectl create namespace production

# Install with production values (remember to set secrets!)
helm install financial-advisor ./umbrella \
  --namespace production \
  --values environments/prod/values-backend.yaml \
  --values environments/prod/values-frontend.yaml \
  --set financial-advisor-backend.image.repository=your-registry.io/financial-advisor-agent \
  --set financial-advisor-frontend.image.repository=your-registry.io/financial-advisor-agent-ui \
  --set financial-advisor-backend.secrets.openaiApiKey="YOUR_OPENAI_API_KEY"
```

See [SECRETS.md](./SECRETS.md) for production secret management options.

## Components

### Backend Chart

The backend chart deploys:
- **FastAPI Application**: Portfolio-aware conversational API
- **PostgreSQL Database**: Persistent storage for holdings and preferences
- **Redis Cache**: Session state and conversation memory

**Key Features:**
- Health checks on `/health` endpoint
- Horizontal Pod Autoscaling support
- Ingress configuration for external access
- Configurable resource limits
- Security context with non-root user

### Frontend Chart

The frontend chart deploys:
- **React Application**: Portfolio management UI
- **Nginx Server**: Serves static assets with SPA routing

**Key Features:**
- Runtime environment variable injection
- Health checks on `/health` endpoint
- Horizontal Pod Autoscaling support
- Ingress configuration with TLS
- Optimized nginx configuration with compression

## Configuration

### Backend Configuration

Key configuration options in `charts/backend/values.yaml`:

```yaml
replicaCount: 1

image:
  repository: financial-advisor-agent
  tag: "dev"

config:
  logLevel: "INFO"
  corsOrigins: "http://localhost:5173"

secrets:
  openaiApiKey: "sk-placeholder"

postgresql:
  enabled: true
  auth:
    password: "changeme123"

redis:
  enabled: true
  auth:
    password: "changeme123"
```

### Frontend Configuration

Key configuration options in `charts/frontend/values.yaml`:

```yaml
replicaCount: 1

image:
  repository: financial-advisor-agent-ui
  tag: "dev"

config:
  # Backend API URL
  apiUrl: "http://financial-advisor-backend:8000"

ingress:
  enabled: false
```

## Deployment Scenarios

### Scenario 1: Local Development (Minikube/Kind)

```bash
# Create namespace
kubectl create namespace dev

# Install charts
helm install financial-advisor ./umbrella -n dev

# Port-forward services
kubectl port-forward svc/financial-advisor-frontend 8080:80 -n dev
kubectl port-forward svc/financial-advisor-backend 8000:8000 -n dev

# Access application
open http://localhost:8080
```

### Scenario 2: Cloud Deployment with Ingress

```bash
# Ensure cert-manager is installed for TLS
helm repo add jetstack https://charts.jetstack.io
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager --create-namespace \
  --set installCRDs=true

# Install nginx-ingress if not present
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm install nginx-ingress ingress-nginx/ingress-nginx

# Deploy application with ingress enabled
helm install financial-advisor ./umbrella \
  --namespace production \
  --values environments/prod/values-backend.yaml \
  --values environments/prod/values-frontend.yaml \
  --set financial-advisor-backend.ingress.enabled=true \
  --set financial-advisor-frontend.ingress.enabled=true
```

### Scenario 3: Deploy Backend Only

```bash
helm install financial-advisor-backend ./charts/backend \
  --namespace production \
  --values environments/prod/values-backend.yaml
```

### Scenario 4: Deploy with External Database

Disable PostgreSQL and Redis dependencies, provide external connection strings:

```bash
helm install financial-advisor ./umbrella \
  --namespace production \
  --set financial-advisor-backend.postgresql.enabled=false \
  --set financial-advisor-backend.redis.enabled=false \
  --set financial-advisor-backend.secrets.databaseUrl="postgresql://user:pass@external-db:5432/db" \
  --set financial-advisor-backend.secrets.redisUrl="redis://:pass@external-redis:6379/0"
```

## Upgrading

### Upgrade Application

```bash
# Update image tags
helm upgrade financial-advisor ./umbrella \
  --namespace production \
  --reuse-values \
  --set financial-advisor-backend.image.tag=v1.2.0 \
  --set financial-advisor-frontend.image.tag=v1.2.0
```

### Upgrade Configuration

```bash
# Update with new values file
helm upgrade financial-advisor ./umbrella \
  --namespace production \
  --values environments/prod/values-backend.yaml \
  --values environments/prod/values-frontend.yaml
```

### Rollback

```bash
# View release history
helm history financial-advisor -n production

# Rollback to previous version
helm rollback financial-advisor -n production

# Rollback to specific revision
helm rollback financial-advisor 3 -n production
```

## Monitoring and Troubleshooting

### Check Deployment Status

```bash
# View all resources
kubectl get all -n production

# Check pod status
kubectl get pods -n production

# View pod logs
kubectl logs -f deployment/financial-advisor-backend -n production
kubectl logs -f deployment/financial-advisor-frontend -n production
```

### Health Checks

```bash
# Check backend health
kubectl exec -it deployment/financial-advisor-backend -n production -- \
  curl http://localhost:8000/health

# Check frontend health
kubectl exec -it deployment/financial-advisor-frontend -n production -- \
  curl http://localhost/health
```

### Debug Pod Issues

```bash
# Describe pod for events
kubectl describe pod <pod-name> -n production

# Get detailed events
kubectl get events -n production --sort-by='.lastTimestamp'

# Execute shell in pod
kubectl exec -it <pod-name> -n production -- /bin/sh
```

### Database Connection Issues

```bash
# Check PostgreSQL pod
kubectl logs -f deployment/financial-advisor-backend-postgresql -n production

# Test database connection from backend pod
kubectl exec -it deployment/financial-advisor-backend -n production -- \
  python -c "import psycopg2; psycopg2.connect('$DATABASE_URL')"
```

## Uninstalling

```bash
# Uninstall release
helm uninstall financial-advisor -n production

# Delete namespace (removes all resources)
kubectl delete namespace production
```

Note: PersistentVolumeClaims are not deleted by default. Delete manually if needed:

```bash
kubectl delete pvc -n production --all
```

## Customization

### Custom Values Override

Create a custom values file:

```yaml
# custom-values.yaml
financial-advisor-backend:
  replicaCount: 5
  resources:
    limits:
      cpu: 2000m
      memory: 2Gi

financial-advisor-frontend:
  replicaCount: 3
```

Apply it:

```bash
helm install financial-advisor ./umbrella \
  --namespace production \
  --values environments/prod/values-backend.yaml \
  --values environments/prod/values-frontend.yaml \
  --values custom-values.yaml
```

### Modifying Templates

To customize Kubernetes resources, edit files in `charts/*/templates/`.

After making changes, validate with:

```bash
# Dry-run to check for errors
helm install financial-advisor ./umbrella --dry-run --debug

# Template rendering to see output
helm template financial-advisor ./umbrella > output.yaml
```

## CI/CD Integration

### GitHub Actions Example

```yaml
name: Deploy to Kubernetes

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Configure kubectl
        uses: azure/k8s-set-context@v3
        with:
          kubeconfig: ${{ secrets.KUBE_CONFIG }}

      - name: Deploy with Helm
        run: |
          helm upgrade --install financial-advisor ./umbrella \
            --namespace production \
            --values environments/prod/values-backend.yaml \
            --values environments/prod/values-frontend.yaml \
            --set financial-advisor-backend.image.tag=${{ github.sha }} \
            --set financial-advisor-frontend.image.tag=${{ github.sha }}
```

## Best Practices

1. **Use specific image tags** - Avoid `:latest` in production
2. **Enable resource limits** - Prevent resource exhaustion
3. **Configure health checks** - Ensure proper pod lifecycle management
4. **Use external secrets** - Don't commit secrets to git (see SECRETS.md)
5. **Enable HPA** - Scale based on load in production
6. **Monitor deployments** - Use kubectl rollout status
7. **Test in staging** - Always test changes before production
8. **Backup databases** - Regular PVC and database backups

## Support

For issues or questions:
- Backend API: See `/path/to/financial-advisor-agent` repository
- Frontend UI: See `/path/to/financial-advisor-agent-ui` repository
- Charts: Open an issue in this repository

## License

See LICENSE file in each component repository.
