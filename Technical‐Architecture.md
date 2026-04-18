# Technical Architecture: How G.U.I.D.E. Is Built

## Overview

The G.U.I.D.E. platform is a modular, cloud-native AI system designed for high-throughput customer service and philanthropy orchestration. This page documents the core architectural components, data flow, infrastructure stack, and integration patterns that power the platform.

---

## Architecture Principles

- **Modular by design**: Each pillar (Intent, Sentiment, Escalation, Philanthropy) operates as an independent service
- **Event-driven**: Components communicate via message queues, enabling async processing and resilience
- **Human-in-the-loop**: Every AI decision has a defined override and escalation path
- **Privacy-first**: PII is encrypted in transit and at rest; minimal data retention policies enforced
- **Horizontally scalable**: Stateless services autoscale based on conversation volume

---

## System Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                     Client Layer                            │
│   Web Chat Widget │ Mobile SDK │ API Integrations           │
└────────────────────────┬────────────────────────────────────┘
                         │ HTTPS / WebSocket
┌────────────────────────▼────────────────────────────────────┐
│                   API Gateway / Load Balancer               │
│               Auth │ Rate Limiting │ Routing                │
└──────┬──────────────┬──────────────┬──────────────┬─────────┘
       │              │              │              │
┌──────▼──────┐ ┌─────▼─────┐ ┌────▼────┐ ┌──────▼──────────┐
│   Intent    │ │ Sentiment │ │ Escala- │ │  Philanthropy   │
│  Detection  │ │  Engine   │ │  tion   │ │     Engine      │
│   Service   │ │           │ │ Router  │ │                 │
└──────┬──────┘ └─────┬─────┘ └────┬────┘ └──────┬──────────┘
       │              │             │              │
┌──────▼──────────────▼─────────────▼──────────────▼─────────┐
│                    Orchestration Layer                      │
│         LLM Routing │ Context Management │ Memory          │
└─────────────────────────────┬───────────────────────────────┘
                              │
┌─────────────────────────────▼───────────────────────────────┐
│                      Data Layer                             │
│  Vector DB (RAG) │ PostgreSQL │ Redis Cache │ S3 Storage   │
└─────────────────────────────────────────────────────────────┘
```

---

## Core Services

### 1. API Gateway
- Handles authentication (JWT / API keys)
- Rate limiting per customer tier
- Routes to appropriate microservice
- WebSocket management for real-time chat

### 2. Intent Detection Service
- NLP pipeline: tokenization → embedding → classification
- Vector similarity search against intent library
- Confidence scoring and fallback routing
- See [Intent-Detection](Intent-Detection) for full documentation

### 3. Sentiment Engine
- Real-time emotion classification per conversation turn
- Rolling sentiment window calculation
- Escalation signal generation
- See [Understanding-Sentiment](Understanding-Sentiment) for full documentation

### 4. Escalation Router
- Rule-based and ML-driven escalation decisions
- Agent availability and skill matching
- SLA enforcement by account tier
- See [Escalation-Protocols](Escalation-Protocols) for full documentation

### 5. Philanthropy Engine
- Donor/volunteer profile matching
- Campaign recommendation engine
- Giving motivation detection
- See [Philanthropy-Engine](Philanthropy-Engine) for full documentation

### 6. Orchestration Layer
- Maintains conversation context and memory
- Routes between LLMs (GPT-4, Claude, local models)
- Injects system prompts with intent, sentiment, and user context
- Manages multi-turn dialogue state

---

## Data Architecture

### Vector Database (RAG Pipeline)
Used for semantic search across:
- Knowledge base articles
- Previous conversation resolutions
- Donor campaign histories

**Stack**: Pinecone or Weaviate (configurable)

### Primary Database
- **PostgreSQL**: User profiles, session records, escalation logs, campaign data
- **Partitioned by tenant** for multi-tenant isolation

### Caching Layer
- **Redis**: Session state, intent classification cache, rate limit counters
- TTL policies: session data (30 min), classification cache (5 min)

### File Storage
- **S3-compatible**: Conversation transcripts, model artifacts, audit logs

---

## LLM Integration

G.U.I.D.E. supports multiple LLM backends via an abstraction layer:

| Provider | Use Case |
|----------|----------|
| OpenAI GPT-4o | Primary response generation |
| Anthropic Claude | Complex reasoning, policy compliance |
| Local (Ollama) | Privacy-sensitive deployments |
| Fine-tuned models | Domain-specific intent classification |

The orchestration layer selects the appropriate model based on:
- Query complexity
- Latency requirements
- Data residency constraints
- Cost optimization rules

---

## Security Architecture

- **Authentication**: OAuth 2.0 / JWT for API access
- **Encryption**: TLS 1.3 in transit; AES-256 at rest
- **RBAC**: Role-based access control for agent and admin interfaces
- **Audit Logging**: All interactions logged with immutable timestamps
- **PII Handling**: Automatic PII detection and masking in transcripts
- **Compliance**: SOC 2 Type II aligned; GDPR and CCPA ready

---

## Deployment Architecture

See [Deployment-Guide](Deployment-Guide) for detailed setup instructions.

**Default stack**:
- Container orchestration: Kubernetes (K8s)
- CI/CD: GitHub Actions
- Observability: Grafana + Prometheus
- Secrets: HashiCorp Vault or AWS Secrets Manager

---

## Related Pages
- [Intent-Detection](Intent-Detection) — NLP pipeline internals
- [Understanding-Sentiment](Understanding-Sentiment) — Emotion classification system
- [Escalation-Protocols](Escalation-Protocols) — Routing and handoff logic
- [API-Reference](API-Reference) — Full REST API documentation
- [Deployment-Guide](Deployment-Guide) — Infrastructure setup and configuration