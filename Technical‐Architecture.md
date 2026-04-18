# Technical Architecture

This document describes the system architecture powering the G.U.I.D.E. Platform.

## System Overview

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web Interface]
        API_CLIENT[API Clients]
        MOBILE[Mobile Apps]
    end

    subgraph "API Gateway"
        GW[Load Balancer / API Gateway]
        AUTH[Auth Service - JWT/OAuth2]
    end

    subgraph "G.U.I.D.E. Core"
        ORCH[Agent Orchestrator]
        CS_AGENT[Customer Service Agent]
        SENTIMENT[Sentiment & Empathy Engine]
        HITL[Human-in-the-Loop Interface]
        BIAS[Bias Audit Module]
    end

    subgraph "Philanthropic Engine"
        GIVING[Charitable Giving Logic]
        CHARITY_API[Charity API Integrations]
        TRANSPARENCY[Transparency Dashboard]
    end

    subgraph "Data Layer"
        PG[(PostgreSQL)]
        REDIS[(Redis Cache)]
        VECTOR[(Vector DB - Embeddings)]
        S3[(Object Storage)]
    end

    subgraph "ML Platform"
        LLM[LLM Gateway - OpenAI/Anthropic]
        FINE_TUNE[Fine-tuned Domain Models]
        EMBED[Embedding Service]
    end

    WEB --> GW
    API_CLIENT --> GW
    MOBILE --> GW
    GW --> AUTH
    AUTH --> ORCH
    ORCH --> CS_AGENT
    ORCH --> SENTIMENT
    ORCH --> HITL
    CS_AGENT --> LLM
    CS_AGENT --> FINE_TUNE
    SENTIMENT --> EMBED
    ORCH --> GIVING
    GIVING --> CHARITY_API
    GIVING --> TRANSPARENCY
    CS_AGENT --> PG
    CS_AGENT --> REDIS
    EMBED --> VECTOR
    BIAS --> PG
```

---

## Component Descriptions

### Agent Orchestrator
The central nervous system of the platform. Routes requests to specialized agents based on intent classification. Enforces the Autonomy Pyramid rules, ensuring Level 4 (Act) decisions are logged and auditable.

### Customer Service Agent
A fine-tuned LLM specialized in empathetic, accurate customer service responses. Integrates with:
- **RAG Pipeline** for knowledge-base retrieval (Vector DB).
- **Sentiment Engine** for real-time tone adjustment.
- **HITL Module** for escalation to human agents.

### Sentiment & Empathy Engine
Analyzes customer messages for:
- Emotional state (frustration, satisfaction, confusion).
- Urgency level (priority routing).
- Cultural and linguistic nuance.

### Bias Audit Module
Continuously monitors all agent outputs for:
- Demographic disparities in response quality.
- Discriminatory language patterns.
- Inequitable routing decisions.

Reports are generated weekly and stored in PostgreSQL for governance review.

---

## Technology Stack

| Layer | Technology | Rationale |
|---|---|---|
| Backend | Python / FastAPI | Performance + AI ecosystem |
| Frontend | React + TypeScript | Type-safe, scalable UI |
| Database | PostgreSQL + Redis | Relational + caching |
| Vector DB | Pinecone / Qdrant | Semantic search for RAG |
| LLM | OpenAI GPT-4o / Anthropic Claude | Best-in-class reasoning |
| Infra | AWS / Kubernetes | Scalable cloud deployment |
| Auth | Auth0 / JWT | Industry standard security |
| Monitoring | Grafana + Prometheus | Real-time observability |
| CI/CD | GitHub Actions | Automated testing & deploy |

---

## Security & Compliance

- **Data Encryption:** AES-256 at rest, TLS 1.3 in transit.
- **PII Handling:** GDPR and CCPA compliant; no PII stored in vector embeddings.
- **Access Control:** RBAC with least-privilege principle.
- **Audit Logs:** Immutable logs for all Level 3 and Level 4 agent decisions.
- **Penetration Testing:** Quarterly third-party security audits.

---

## Deployment Architecture

```
Production Environment:
├── us-east-1 (Primary)
│   ├── EKS Cluster (API + Agents)
│   ├── RDS PostgreSQL Multi-AZ
│   └── ElastiCache Redis
├── us-west-2 (Failover)
│   └── Read Replicas
└── CloudFront CDN (Static Assets)
```