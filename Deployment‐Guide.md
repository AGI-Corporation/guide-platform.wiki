# Deployment Guide: Setting Up the G.U.I.D.E. Platform

## Overview

This guide covers everything needed to deploy the G.U.I.D.E. platform — from local development to production-grade Kubernetes deployments. Follow the steps in order for a clean setup.

---

## Prerequisites

| Requirement | Minimum Version | Notes |
|------------|----------------|-------|
| Docker | 24.x+ | Container runtime |
| Kubernetes (K8s) | 1.28+ | Production orchestration |
| Helm | 3.x+ | K8s package manager |
| Node.js | 20.x LTS | API and frontend services |
| PostgreSQL | 15+ | Primary database |
| Redis | 7.x+ | Caching layer |
| Python | 3.11+ | ML services |

**Accounts required**:
- GitHub (for source access)
- OpenAI or Anthropic API key (for LLM services)
- Pinecone or Weaviate account (for vector database)
- AWS, GCP, or Azure account (for production cloud hosting)

---

## Quick Start (Local Development)

### 1. Clone the Repository

```bash
git clone https://github.com/AGI-Corporation/guide-platform.git
cd guide-platform
```

### 2. Configure Environment Variables

```bash
cp .env.example .env
```

Edit `.env` with your credentials:

```env
# LLM Configuration
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...

# Database
DATABASE_URL=postgresql://guide:password@localhost:5432/guide_db
REDIS_URL=redis://localhost:6379

# Vector Database
PINECONE_API_KEY=...
PINECONE_ENVIRONMENT=us-east-1-aws

# Authentication
JWT_SECRET=your-secret-key-min-32-chars
API_KEY_SALT=your-salt-value

# Platform
PLATFORM_ENV=development
LOG_LEVEL=debug
```

### 3. Start Services with Docker Compose

```bash
docker compose up -d
```

This starts:
- `guide-api` — Core REST API (port 8000)
- `guide-worker` — Background job processor
- `postgres` — Primary database (port 5432)
- `redis` — Cache (port 6379)
- `guide-dashboard` — Admin UI (port 3000)

### 4. Run Database Migrations

```bash
docker compose exec guide-api npm run db:migrate
docker compose exec guide-api npm run db:seed
```

### 5. Verify Installation

```bash
curl http://localhost:8000/health
# Expected: {"status": "ok", "version": "1.x.x"}
```

---

## Production Deployment (Kubernetes)

### 1. Install via Helm

```bash
helm repo add guide-platform https://charts.guide-platform.io
helm repo update

helm install guide-platform guide-platform/guide \
  --namespace guide \
  --create-namespace \
  --values values-production.yaml
```

### 2. Production `values-production.yaml` Template

```yaml
replicaCount:
  api: 3
  worker: 2

image:
  repository: ghcr.io/agi-corporation/guide-platform
  tag: "1.0.0"

ingress:
  enabled: true
  host: api.your-domain.com
  tls: true
  certManager: true

database:
  external: true
  url: "postgresql://user:pass@your-rds-host:5432/guide_db"

redis:
  external: true
  url: "redis://your-elasticache-host:6379"

secrets:
  openaiApiKey: "sk-..."
  jwtSecret: "..."

autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70

monitoring:
  prometheus: true
  grafana: true
```

### 3. Verify Deployment

```bash
kubectl get pods -n guide
kubectl logs -n guide deployment/guide-api
```

---

## CI/CD Pipeline

The platform ships with a GitHub Actions workflow (`.github/workflows/deploy.yml`):

**Triggers**:
- Push to `main` → deploy to staging
- GitHub Release tag → deploy to production

**Pipeline steps**:
1. Run tests (`npm test`)
2. Build Docker image
3. Push to GitHub Container Registry
4. Run database migrations
5. Deploy to Kubernetes via Helm upgrade
6. Run smoke tests
7. Notify Slack on success/failure

---

## Observability Setup

### Prometheus + Grafana

The platform exposes metrics at `/metrics`. Pre-built dashboards are included for:
- API request rates and latencies
- Intent classification throughput
- Sentiment score distributions
- Escalation rates by trigger type
- LLM token usage and cost

```bash
# Access Grafana (after Helm install)
kubectl port-forward -n guide svc/grafana 3000:80
# Open: http://localhost:3000 (admin/admin)
```

### Log Aggregation

Structured JSON logs are emitted by all services. Compatible with:
- AWS CloudWatch
- Google Cloud Logging
- Datadog
- Elastic Stack (ELK)

---

## Environment Tiers

| Environment | Purpose | Branch | Auto-deploy |
|------------|---------|--------|-------------|
| `local` | Developer machines | any | No |
| `staging` | Integration testing | `main` | Yes |
| `production` | Live traffic | Release tags | Yes (gated) |

---

## Security Checklist

Before going to production, verify:

- [ ] All secrets stored in Vault or K8s Secrets (not in code)
- [ ] TLS enabled on all ingress endpoints
- [ ] Database not publicly accessible
- [ ] API rate limiting configured
- [ ] RBAC roles configured for all team members
- [ ] Audit logging enabled
- [ ] PII masking tested in transcripts
- [ ] Backup schedule configured for PostgreSQL
- [ ] DDoS protection enabled (CloudFlare or equivalent)

---

## Troubleshooting

| Issue | Likely Cause | Resolution |
|-------|-------------|------------|
| API returns 500 on `/interactions` | Missing LLM API key | Check `OPENAI_API_KEY` in env |
| Vector search returning no results | Empty Pinecone index | Run `npm run seed:intents` |
| Escalations not routing | Redis connection failure | Verify `REDIS_URL` and Redis health |
| Sentiment always 0.5 | ML model not loaded | Check worker logs for model load errors |
| Dashboard not loading | Port conflict | Check port 3000 availability |

---

## Support and Updates

- **GitHub Issues**: https://github.com/AGI-Corporation/guide-platform/issues
- **Changelog**: See `CHANGELOG.md` in the repository
- **Security issues**: Email security@guide-platform.io (do not open public issues)

---

## Related Pages
- [Technical-Architecture](Technical-Architecture) — System design overview
- [API-Reference](API-Reference) — Full API documentation
- [Agent-Roles](Agent-Roles) — Configuring user roles post-deployment
- [Home](Home) — Platform overview and navigation