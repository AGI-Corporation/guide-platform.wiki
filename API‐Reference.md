# API Reference

The G.U.I.D.E. Platform exposes a RESTful API for third-party integrations, custom dashboards, and enterprise clients.

**Base URL:** `https://api.guide-platform.ai/v1`

**Authentication:** All endpoints require a Bearer token in the `Authorization` header.

```
Authorization: Bearer <your_api_token>
```

---

## Endpoints

### Customer Service Agent

#### `POST /interactions`
Submit a new customer interaction to the agent.

**Request Body:**
```json
{
  "customer_id": "string",
  "channel": "chat | email | voice",
  "message": "string",
  "context": {
    "account_tier": "string",
    "previous_interactions": 3
  }
}
```

**Response:**
```json
{
  "interaction_id": "int_abc123",
  "agent_response": "string",
  "autonomy_level": 2,
  "sentiment_score": 0.72,
  "escalated_to_human": false,
  "donation_triggered": true,
  "donation_amount": 0.10
}
```

---

#### `GET /interactions/{interaction_id}`
Retrieve details of a specific interaction.

**Parameters:**
- `interaction_id` (path): Unique interaction identifier.

**Response:**
```json
{
  "interaction_id": "int_abc123",
  "status": "resolved",
  "resolution_quality_score": 0.87,
  "timestamp": "2025-01-15T14:23:00Z",
  "agent_id": "cs_agent_v2",
  "human_reviewed": false
}
```

---

### Philanthropic Engine

#### `GET /philanthropy/impact`
Retrieve aggregated impact metrics.

**Query Parameters:**
- `period` (optional): `monthly | quarterly | annual` (default: `monthly`)
- `org_id` (optional): Filter by organization.

**Response:**
```json
{
  "period": "monthly",
  "total_interactions": 45230,
  "donations_triggered": 38920,
  "total_amount_usd": 3892.00,
  "causes": [
    { "name": "Global Health", "amount": 1634.64, "percentage": 42 },
    { "name": "Climate", "amount": 1167.60, "percentage": 30 },
    { "name": "Education", "amount": 700.56, "percentage": 18 },
    { "name": "Poverty Relief", "amount": 389.20, "percentage": 10 }
  ]
}
```

---

#### `GET /philanthropy/transactions`
List individual donation transactions.

**Query Parameters:**
- `page` (optional): Page number (default: 1)
- `limit` (optional): Results per page (default: 50, max: 200)
- `org_id` (optional): Filter by organization.

---

### Bias Audit

#### `GET /audit/reports`
Retrieve bias audit reports.

**Query Parameters:**
- `period`: `weekly | monthly`

**Response:**
```json
{
  "report_id": "audit_2025_01",
  "period": "2025-01",
  "flagged_interactions": 23,
  "bias_categories": {
    "demographic_disparity": 12,
    "language_pattern": 8,
    "routing_inequity": 3
  },
  "overall_pass": true
}
```

---

## Rate Limits

| Plan | Requests/min | Requests/day |
|---|---|---|
| Starter | 60 | 10,000 |
| Professional | 300 | 100,000 |
| Enterprise | Unlimited | Unlimited |

---

## Error Codes

| Code | Meaning |
|---|---|
| `400` | Bad Request – Invalid payload |
| `401` | Unauthorized – Invalid or missing token |
| `403` | Forbidden – Insufficient permissions |
| `404` | Not Found – Resource does not exist |
| `429` | Too Many Requests – Rate limit exceeded |
| `500` | Internal Server Error – Contact support |

---

## SDKs & Client Libraries

- **Python:** `pip install guide-platform-sdk`
- **JavaScript/TypeScript:** `npm install @guide-platform/sdk`
- **Go:** `go get github.com/AGI-Corporation/guide-platform-go`

Full SDK documentation available at [docs.guide-platform.ai](https://docs.guide-platform.ai).