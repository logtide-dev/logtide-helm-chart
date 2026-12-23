<p align="center">
  <img src="https://raw.githubusercontent.com/logtide-dev/logtide/main/docs/images/logo.png" alt="LogTide Logo" width="400">
</p>

# LogTide Helm Chart

A Helm chart for deploying LogTide on Kubernetes.

## Introduction

This chart bootstraps a LogTide deployment on a Kubernetes cluster using the Helm package manager.

## Prerequisites

- Kubernetes 1.25+
- Helm 3.10+
- PV provisioner support in the underlying infrastructure

## Installing the Chart

```bash
helm install logtide ./logtide \
  --namespace logtide \
  --create-namespace \
  --set timescaledb.auth.password=<password> \
  --set timescaledb.auth.postgresPassword=<password> \
  --set redis.auth.password=<password>
```

## Configuration

The following table lists the configurable parameters and their default values.

### Global

| Parameter | Description | Default |
|-----------|-------------|---------|
| `global.imagePullSecrets` | Image pull secrets | `[]` |
| `global.storageClass` | Storage class for PVCs | `""` |

### Backend

| Parameter | Description | Default |
|-----------|-------------|---------|
| `backend.enabled` | Enable backend | `true` |
| `backend.replicaCount` | Number of replicas | `2` |
| `backend.image.repository` | Image repository | `ghcr.io/logtide-dev/logtide-backend` |
| `backend.image.tag` | Image tag | `""` (uses appVersion) |
| `backend.resources.requests.cpu` | CPU request | `100m` |
| `backend.resources.requests.memory` | Memory request | `256Mi` |
| `backend.resources.limits.cpu` | CPU limit | `1000m` |
| `backend.resources.limits.memory` | Memory limit | `1Gi` |
| `backend.autoscaling.enabled` | Enable HPA | `true` |
| `backend.autoscaling.minReplicas` | Min replicas | `2` |
| `backend.autoscaling.maxReplicas` | Max replicas | `10` |

### Frontend

| Parameter | Description | Default |
|-----------|-------------|---------|
| `frontend.enabled` | Enable frontend | `true` |
| `frontend.replicaCount` | Number of replicas | `2` |
| `frontend.image.repository` | Image repository | `ghcr.io/logtide-dev/logtide-frontend` |
| `frontend.resources.requests.cpu` | CPU request | `50m` |
| `frontend.resources.requests.memory` | Memory request | `128Mi` |

### Worker

| Parameter | Description | Default |
|-----------|-------------|---------|
| `worker.enabled` | Enable worker | `true` |
| `worker.replicaCount` | Number of replicas | `2` |
| `worker.autoscaling.enabled` | Enable HPA | `true` |
| `worker.autoscaling.maxReplicas` | Max replicas | `8` |

### TimescaleDB

| Parameter | Description | Default |
|-----------|-------------|---------|
| `timescaledb.enabled` | Deploy TimescaleDB | `true` |
| `timescaledb.image.repository` | Image repository | `timescale/timescaledb` |
| `timescaledb.image.tag` | Image tag | `latest-pg15` |
| `timescaledb.auth.database` | Database name | `logtide` |
| `timescaledb.auth.username` | Database user | `logtide` |
| `timescaledb.auth.password` | Database password | `""` (required) |
| `timescaledb.persistence.enabled` | Enable persistence | `true` |
| `timescaledb.persistence.size` | PVC size | `50Gi` |

### Redis

| Parameter | Description | Default |
|-----------|-------------|---------|
| `redis.enabled` | Deploy Redis | `true` |
| `redis.image.repository` | Image repository | `redis` |
| `redis.image.tag` | Image tag | `7-alpine` |
| `redis.auth.enabled` | Enable authentication | `true` |
| `redis.auth.password` | Redis password | `""` (required) |
| `redis.persistence.enabled` | Enable persistence | `true` |
| `redis.persistence.size` | PVC size | `10Gi` |

### Ingress

| Parameter | Description | Default |
|-----------|-------------|---------|
| `ingress.enabled` | Enable Ingress | `false` |
| `ingress.className` | Ingress class | `nginx` |
| `ingress.hosts` | Ingress hosts | See values.yaml |
| `ingress.tls` | TLS configuration | `[]` |

### Application Config

| Parameter | Description | Default |
|-----------|-------------|---------|
| `config.nodeEnv` | Node environment | `production` |
| `config.logLevel` | Log level | `info` |
| `config.jwtSecret` | JWT secret | `""` (auto-generated) |
| `config.sessionSecret` | Session secret | `""` (auto-generated) |
| `config.apiKeySecret` | API key secret | `""` (auto-generated) |
| `config.rateLimit.max` | Requests per window | `1000` |
| `config.authRateLimit.login` | Login attempts per window | `20` |
| `config.retention.logs` | Log retention (days) | `30` |
| `config.smtp.enabled` | Enable SMTP | `false` |
| `config.smtp.existingSecret` | Secret with `SMTP_USER` and `SMTP_PASS` | `""` |

### Monitoring

| Parameter | Description | Default |
|-----------|-------------|---------|
| `metrics.enabled` | Enable metrics | `true` |
| `metrics.serviceMonitor.enabled` | Enable ServiceMonitor | `false` |
| `metrics.serviceMonitor.interval` | Scrape interval | `30s` |

### Network policy

| Parameter | Description | Default |
|-----------|-------------|---------|
| `networkPolicy.enabled` | Enable the NetworkPolicy | `false` |
| `networkPolicy.ingressController.namespaceSelector` | Namespace selector of the ingress controller | `{}` (common controller namespaces) |
| `networkPolicy.allowedNamespaces` | Other namespaces allowed in | `[]` |
| `networkPolicy.externalServices.database` | Allowed destinations of the external PostgreSQL | `[]` (any) |
| `networkPolicy.externalServices.redis` | Same, external Redis | `[]` (any) |
| `networkPolicy.externalServices.clickhouse` | Same, ClickHouse | `[]` (any) |
| `networkPolicy.externalServices.mongodb` | Same, MongoDB | `[]` (any) |

With the policy on, outgoing connections to an external PostgreSQL, Redis,
ClickHouse or MongoDB are allowed on their port only (MongoDB: the ports in
`mongodb.uri`, else `mongodb.port`; set `mongodb.port` when the URI comes from a
secret).

## Passwords and connection URLs

Write passwords as they are. When one (or the database user or name) has
characters that are not safe in a URL, such as `@ # / : ? %` or a space, the
chart passes `DB_HOST`, `DB_USER`, `DB_PASSWORD`, ... and leaves out
`DATABASE_URL` and `REDIS_URL`: the backend builds and encodes them. It does the
same with `externalDatabase.existingSecret` and `externalRedis.existingSecret`,
whose content it cannot read. This needs backend images 1.6.1 or later. A
`DATABASE_URL` or `REDIS_URL` set in `extraEnv` still wins.

`mongodb.uri` (also from a secret) is passed on unchanged: percent-encode user
and password in it.

## Persistence

Both TimescaleDB and Redis use PersistentVolumeClaims for data persistence. Make sure your cluster has a storage provisioner available.

## Security

- Secrets you do not set are generated on install and kept on upgrade (see [Generated secrets](#generated-secrets))
- Pods run as non-root user (UID 1000)
- Network policies can be enabled for pod-to-pod communication control
- Service mesh support (Istio/Linkerd) available

## Upgrading

```bash
helm upgrade logtide ./logtide --namespace logtide
```

## Generated secrets

`config.apiKeySecret`, `config.jwtSecret`, `config.sessionSecret`,
`timescaledb.auth.password`, `timescaledb.auth.postgresPassword` and
`redis.auth.password` are generated when empty. On `helm upgrade` the chart reads
the Secrets already in the namespace and keeps them.

`helm template`, client side dry runs and GitOps tools (Argo CD and others) cannot
read the cluster: there every render creates new values, which invalidates API
keys and locks the application out of its database. **Set all of them** in that
case.

If an earlier upgrade already replaced them, set the original values again. The
database keeps the password it was created with: put that one in
`timescaledb.auth.password`, or change it with `ALTER ROLE`.

## Uninstalling

```bash
helm uninstall logtide --namespace logtide
```
