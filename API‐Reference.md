# API Reference

## Overview

The G.U.I.D.E. Platform exposes a RESTful API for integrating customer service and philanthropy AI capabilities into your applications. All endpoints require authentication via Bearer token unless otherwise noted.

**Base URL**: `https://api.guide-platform.io/v1`

**Authentication**: `Authorization: Bearer <your_api_key>`

**Content-Type**: `application/json`

---

## Authentication

### Get API Token
```
POST /auth/token
```

**Request Body**:
```json
{
  "client_id": "your_client_id",
  "client_secret": "your_client_secret",
  "grant_type": "client_credentials"
}
```

**Response**:
```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5...",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

---

## Interactions

### Create Interaction
Starts a new customer interaction session.

```
POST /interactions
```

**Request Body**:
```json
{
  "user_id": "usr_123",
  "channel": "web_chat",
  "message": "I need help with my recent order",
  "metadata": {
    "account_tier": "premium",
    "locale": "en-US"
  }
}
```

**Response**:
```json
{
  "interaction_id": "int_abc456",
  "session_id": "sess_xyz789",
  "intent": {
    "label": "order_inquiry",
    "confidence": 0.91,
    "entities": {
      "topic": "recent_order"
    }
  },
  "sentiment": {
    "label": "neutral",
    "score": 0.55,
    "arousal": "low"
  },
  "response": {
    "text": "I'd be happy to help with your order. Could you share your order number?",
    "tone": "helpful"
  },
  "escalation_flag": false
}
```

### Continue Interaction
Sends a follow-up message in an existing session.

```
POST /interactions/{interaction_id}/messages
```

**Path Parameters**:
- `interaction_id` (string, required): The ID of the active interaction

**Request Body**:
```json
{
  "message": "My order number is 8675309 and it hasn't arrived",
  "turn": 2
}
```

**Response**: Same schema as `POST /interactions` with updated `intent`, `sentiment`, and `response`.

---

## Escalations

### Trigger Escalation
Manually escalates an interaction to a human agent.

```
POST /escalations
```

**Request Body**:
```json
{
  "interaction_id": "int_abc456",
  "reason": "user_request",
  "priority": "high",
  "notes": "User requesting refund, account is premium tier"
}
```

**Response**:
```json
{
  "escalation_id": "esc_8f3a2b",
  "status": "queued",
  "estimated_wait_seconds": 45,
  "agent_specialty": "billing",
  "handoff_message": "Connecting you with a billing specialist now..."
}
```

### Get Escalation Status
```
GET /escalations/{escalation_id}
```

**Response**:
```json
{
  "escalation_id": "esc_8f3a2b",
  "status": "active",
  "agent_id": "agent_007",
  "assigned_at": "2024-01-15T14:32:00Z",
  "resolution": null
}
```

---

## Philanthropy

### Get Campaign Recommendations
Returns campaigns matched to a user's profile and expressed interests.

```
GET /philanthropy/recommendations
```

**Query Parameters**:
- `user_id` (string, required)
- `limit` (integer, optional, default: 5)
- `cause_filter` (string, optional): e.g., `education`, `environment`, `health`

**Response**:
```json
{
  "user_id": "usr_123",
  "recommendations": [
    {
      "campaign_id": "camp_env_01",
      "title": "Ocean Plastic Cleanup Initiative",
      "cause": "environment",
      "match_score": 0.94,
      "suggested_amount": 50,
      "giving_url": "https://donate.guide-platform.io/camp_env_01"
    }
  ]
}
```

### Record Donation Intent
```
POST /philanthropy/donations/intent
```

**Request Body**:
```json
{
  "user_id": "usr_123",
  "campaign_id": "camp_env_01",
  "amount": 50,
  "currency": "USD",
  "motivation_signal": "committed"
}
```

---

## Sessions

### Get Session History
```
GET /sessions/{session_id}
```

**Response**:
```json
{
  "session_id": "sess_xyz789",
  "user_id": "usr_123",
  "started_at": "2024-01-15T14:00:00Z",
  "turns": 4,
  "final_sentiment": "satisfied",
  "resolution_status": "resolved",
  "escalated": false,
  "transcript_url": "https://storage.guide-platform.io/transcripts/sess_xyz789"
}
```

---

## Error Codes

| Code | Meaning |
|------|---------|
| 400 | Bad Request — Invalid parameters |
| 401 | Unauthorized — Invalid or expired token |
| 403 | Forbidden — Insufficient permissions |
| 404 | Not Found — Resource does not exist |
| 422 | Unprocessable Entity — Validation error |
| 429 | Too Many Requests — Rate limit exceeded |
| 500 | Internal Server Error |

---

## Rate Limits

| Tier | Requests/minute | Concurrent sessions |
|------|----------------|---------------------|
| Standard | 60 | 10 |
| Premium | 300 | 50 |
| Enterprise | Unlimited | Unlimited |

---

## Webhooks

Register a webhook to receive real-time events:

```
POST /webhooks
```

**Supported events**:
- `interaction.created`
- `escalation.triggered`
- `escalation.resolved`
- `donation.completed`
- `session.ended`

---

## Related Pages
- [Technical-Architecture](Technical-Architecture) — System design and service overview
- [Intent-Detection](Intent-Detection) — Intent classification details
- [Understanding-Sentiment](Understanding-Sentiment) — Sentiment scoring fields
- [Escalation-Protocols](Escalation-Protocols) — Escalation trigger logic
- [Philanthropy-Engine](Philanthropy-Engine) — Campaign matching system