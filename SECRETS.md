# Secrets Management Guide

This document provides guidance on managing secrets for the Financial Advisor Agent deployment.

## Overview

The application requires several secrets:
- Database connection strings (PostgreSQL)
- Redis connection strings
- OpenAI API key
- Future: Market data provider API keys
- Future: Notification service credentials (SendGrid, Twilio)

## Development Environment

For development, secrets can be provided directly in values files:

```bash
helm install financial-advisor ./umbrella \
  --namespace dev \
  --values environments/dev/values-backend.yaml \
  --values environments/dev/values-frontend.yaml
```

## Production Environment

For production, **NEVER** commit secrets to git. Use one of these approaches:

### Option 1: Command-Line Override (Quick Start)

```bash
helm install financial-advisor ./umbrella \
  --namespace production \
  --values environments/prod/values-backend.yaml \
  --values environments/prod/values-frontend.yaml \
  --set financial-advisor-backend.secrets.openaiApiKey="sk-real-key" \
  --set financial-advisor-backend.secrets.databaseUrl="postgresql://user:pass@host/db" \
  --set financial-advisor-backend.secrets.redisUrl="redis://:pass@host:6379/0"
```

### Option 2: External Secrets Operator (Recommended)

Use [External Secrets Operator](https://external-secrets.io/) to sync secrets from a secret manager.

#### 1. Install External Secrets Operator

```bash
helm repo add external-secrets https://charts.external-secrets.io
helm install external-secrets external-secrets/external-secrets -n external-secrets-system --create-namespace
```

#### 2. Create SecretStore

For AWS Secrets Manager:

```yaml
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: aws-secretsmanager
  namespace: production
spec:
  provider:
    aws:
      service: SecretsManager
      region: us-east-1
      auth:
        secretRef:
          accessKeyIDSecretRef:
            name: awssm-secret
            key: access-key
          secretAccessKeySecretRef:
            name: awssm-secret
            key: secret-access-key
```

#### 3. Create ExternalSecret

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: financial-advisor-secrets
  namespace: production
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secretsmanager
    kind: SecretStore
  target:
    name: financial-advisor-backend-secrets
    creationPolicy: Owner
  data:
    - secretKey: openai-api-key
      remoteRef:
        key: financial-advisor/openai-api-key
    - secretKey: database-url
      remoteRef:
        key: financial-advisor/database-url
    - secretKey: redis-url
      remoteRef:
        key: financial-advisor/redis-url
```

#### 4. Update Helm Chart

Modify `backend/templates/secret.yaml` to use the external secret instead of creating one.

### Option 3: Sealed Secrets

Use [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) to encrypt secrets that can be committed to git.

#### 1. Install Sealed Secrets Controller

```bash
helm repo add sealed-secrets https://bitnami-labs.github.io/sealed-secrets
helm install sealed-secrets sealed-secrets/sealed-secrets -n kube-system
```

#### 2. Create and Seal a Secret

```bash
# Create a secret
kubectl create secret generic financial-advisor-secrets \
  --from-literal=openai-api-key=sk-real-key \
  --from-literal=database-url=postgresql://user:pass@host/db \
  --dry-run=client -o yaml > secret.yaml

# Seal it
kubeseal -f secret.yaml -w sealed-secret.yaml

# sealed-secret.yaml can now be committed to git
```

#### 3. Apply Sealed Secret

```bash
kubectl apply -f sealed-secret.yaml -n production
```

### Option 4: HashiCorp Vault

Use [Vault Agent Injector](https://www.vaultproject.io/docs/platform/k8s/injector) to inject secrets as files.

#### 1. Install Vault

```bash
helm repo add hashicorp https://helm.releases.hashicorp.com
helm install vault hashicorp/vault -n vault --create-namespace
```

#### 2. Configure Vault

```bash
# Enable Kubernetes auth
vault auth enable kubernetes

# Create policy
vault policy write financial-advisor - <<EOF
path "secret/data/financial-advisor/*" {
  capabilities = ["read"]
}
EOF

# Create role
vault write auth/kubernetes/role/financial-advisor \
  bound_service_account_names=financial-advisor-backend \
  bound_service_account_namespaces=production \
  policies=financial-advisor \
  ttl=24h
```

#### 3. Add Annotations to Deployment

```yaml
annotations:
  vault.hashicorp.com/agent-inject: "true"
  vault.hashicorp.com/role: "financial-advisor"
  vault.hashicorp.com/agent-inject-secret-openai: "secret/data/financial-advisor/openai"
  vault.hashicorp.com/agent-inject-template-openai: |
    {{- with secret "secret/data/financial-advisor/openai" -}}
    export OPENAI_API_KEY="{{ .Data.data.api_key }}"
    {{- end }}
```

## Secret Rotation

### Rotating Database Password

1. Update password in your secret manager
2. Update the Kubernetes secret (if using manual secrets)
3. Restart pods to pick up new credentials:

```bash
kubectl rollout restart deployment/financial-advisor-backend -n production
```

### Rotating API Keys

For zero-downtime rotation:
1. Obtain new API key
2. Update secret with new key
3. Rolling restart will gradually update pods:

```bash
kubectl rollout restart deployment/financial-advisor-backend -n production
```

## Security Best Practices

1. **Never commit secrets to git** - Use .gitignore for sensitive files
2. **Use RBAC** - Restrict who can view secrets in Kubernetes
3. **Enable encryption at rest** - Configure etcd encryption
4. **Rotate regularly** - Implement a rotation policy
5. **Audit access** - Monitor who accesses secrets
6. **Use separate secrets per environment** - Dev secrets should never work in production
7. **Principle of least privilege** - Each component should only access secrets it needs

## Troubleshooting

### Secret not found

```bash
# Check if secret exists
kubectl get secret financial-advisor-backend -n production

# View secret keys (not values)
kubectl describe secret financial-advisor-backend -n production

# Decode secret (careful - exposes values)
kubectl get secret financial-advisor-backend -n production -o jsonpath='{.data.openai-api-key}' | base64 -d
```

### Pod not starting due to secret

```bash
# Check pod events
kubectl describe pod <pod-name> -n production

# Check logs
kubectl logs <pod-name> -n production
```

### External Secrets not syncing

```bash
# Check ExternalSecret status
kubectl describe externalsecret financial-advisor-secrets -n production

# Check External Secrets Operator logs
kubectl logs -n external-secrets-system -l app.kubernetes.io/name=external-secrets
```
