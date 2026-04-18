# Agent Roles: Human and AI Collaboration in G.U.I.D.E.

## Overview

The G.U.I.D.E. platform is designed around a **hybrid intelligence model** — AI handles the high-volume, pattern-driven workload while human agents focus on complex, emotionally nuanced, and relationship-critical interactions. This page defines the roles, responsibilities, and tooling for every actor in the system.

---

## The Agent Ecosystem

```
┌─────────────────────────────────────────────────┐
│                  G.U.I.D.E. Platform            │
│                                                 │
│  ┌─────────────┐    ┌────────────────────────┐  │
│  │   AI Agent  │───▶│  Human Service Agent   │  │
│  │ (Automated) │    │   (Escalation Target)  │  │
│  └─────────────┘    └────────────────────────┘  │
│         │                      │                │
│         ▼                      ▼                │
│  ┌─────────────┐    ┌────────────────────────┐  │
│  │  Philanthropy│   │  Campaign Administrator │  │
│  │    Agent    │    │   (Giving Programs)     │  │
│  └─────────────┘    └────────────────────────┘  │
│                           │                     │
│                           ▼                     │
│                  ┌────────────────┐             │
│                  │ Platform Admin │             │
│                  └────────────────┘             │
└─────────────────────────────────────────────────┘
```

---

## Role Definitions

### 1. AI Agent (Automated)

The AI agent is the front-line responder for all incoming interactions. It operates autonomously within defined confidence and sentiment thresholds.

**Capabilities**:
- Classify user intent with confidence scoring
- Detect and track sentiment across conversation turns
- Generate contextually appropriate responses via LLM
- Execute automated workflows (refund lookups, order status, FAQ resolution)
- Trigger escalations based on defined rules
- Surface philanthropy prompts post-resolution

**Limits**:
- Cannot authorize policy exceptions beyond defined rules
- Cannot handle legal or compliance-sensitive matters without human oversight
- Escalates when confidence drops below threshold

---

### 2. Human Service Agent

Human agents receive escalated conversations from the AI. They are equipped with a full context briefing at the moment of handoff.

**Responsibilities**:
- Resolve complex or sensitive customer issues
- Exercise judgment on policy exceptions
- Manage emotionally distressed users with empathy
- Deliver philanthropy prompts (when appropriate, post-resolution)
- Log resolution outcomes to feed back into AI training

**Agent Dashboard Features**:
- Live conversation view with full transcript
- AI-generated context card (intent, sentiment trend, recommended action)
- Customer profile and account tier
- Suggested response templates
- One-click escalation to supervisor
- Philanthropy prompt coaching panel

**Performance Metrics**:
- First Contact Resolution (FCR) rate
- Average Handle Time (AHT)
- Customer Satisfaction Score (CSAT)
- Escalation-to-resolution conversion rate

---

### 3. Philanthropy Agent (Specialized)

Some deployments include dedicated Philanthropy Agents — human agents specialized in donor relations, volunteer coordination, and impact storytelling.

**Responsibilities**:
- Follow up on high-intent donation leads from the AI
- Manage recurring donor relationships
- Coordinate volunteer placement and scheduling
- Handle campaign-specific inquiries
- Represent organization mission in conversations

**Training Focus**:
- Motivational interviewing techniques
- Cause expertise (organization-specific)
- Objection handling for giving hesitations
- Tax and compliance basics for donations

---

### 4. Campaign Administrator

Campaign Administrators manage the philanthropic campaigns within the platform. They do not handle live conversations.

**Responsibilities**:
- Create and publish campaigns (cause, goal, timeline, eligibility)
- Set targeting rules for AI recommendation engine
- Monitor campaign performance dashboards
- Configure corporate matching parameters
- Export reports for nonprofit compliance and board reporting

**Access Level**: Campaign management console only; no access to individual user conversations.

---

### 5. Platform Administrator

Platform Administrators manage the technical and organizational configuration of G.U.I.D.E.

**Responsibilities**:
- Manage user accounts and role assignments
- Configure intent libraries and sentiment thresholds
- Set escalation rules and SLA policies
- Monitor system health and API usage
- Access audit logs and compliance reports
- Manage API keys and webhook configurations

**Access Level**: Full system access including admin console, audit logs, and configuration panels.

---

## Role-Based Access Control (RBAC) Summary

| Role | Customer Data | Conversations | Campaign Mgmt | System Config | Audit Logs |
|------|--------------|---------------|---------------|---------------|------------|
| AI Agent | Read | Read/Write | No | No | No |
| Service Agent | Read | Read/Write | No | No | No |
| Philanthropy Agent | Read | Read/Write | Read | No | No |
| Campaign Admin | No | No | Full | No | No |
| Platform Admin | Read | Read | Read | Full | Full |

---

## Agent Handoff Protocol

When the AI escalates to a human agent:

1. **Conversation paused**: AI stops generating new responses
2. **Context card generated**: Summary of intent, sentiment, history, recommended action
3. **Agent notified**: Push notification or queue alert
4. **Warm message sent to user**: AI confirms connection is in progress
5. **Agent accepts**: Takes ownership of the session
6. **Resolution logged**: Outcome recorded for analytics and training

---

## Related Pages
- [Escalation-Protocols](Escalation-Protocols) — Rules that trigger human agent handoffs
- [Understanding-Sentiment](Understanding-Sentiment) — Sentiment signals agents see in the context card
- [Philanthropy-Engine](Philanthropy-Engine) — How agents deliver giving prompts
- [API-Reference](API-Reference) — Agent management endpoints
- [Deployment-Guide](Deployment-Guide) — Setting up agent accounts and roles