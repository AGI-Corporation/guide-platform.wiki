# Escalation Protocols: When AI Hands Off to Humans

## Overview

The **Escalation Protocols** module defines the rules, thresholds, and workflows that govern when and how the G.U.I.D.E. platform transitions a conversation from automated AI handling to a live human agent. Effective escalation is critical to maintaining trust, resolving complex issues, and ensuring no customer falls through the cracks.

---

## Escalation Philosophy

G.U.I.D.E. operates on a **graduated escalation model**: AI handles what it can, escalates what it should, and always maintains transparency with the user. Escalations are not failures — they are designed handoffs.

**Core principles:**
- Escalate early rather than frustrate the user with repeated failed attempts
- Preserve full conversation context during handoffs
- Allow users to request human support at any time
- Route to the most qualified agent, not just the next available

---

## Escalation Triggers

### Automatic Triggers (System-Initiated)

| Trigger | Condition | Threshold |
|---------|-----------|-----------|
| Sentiment decline | Rolling sentiment average drops | < 0.3 over 3 turns |
| Low intent confidence | System cannot classify intent | Confidence < 0.4 |
| Repeated loops | Same intent detected multiple times | ≥ 3 identical intents |
| High-stakes topic | Legal, medical, financial, safety | Topic flag = true |
| Policy exception | Request outside automated authority | Exception flag = true |
| Profanity / abuse | Detected language threshold | Score > 0.7 |
| Account complexity | Account flags or VIP status | Tier = premium/enterprise |

### User-Initiated Triggers

Users can explicitly request escalation via:
- Phrases: "speak to a human", "talk to an agent", "I want a real person"
- UI button: **"Connect to Support"** in the chat interface
- Inactivity: User stops responding after 3 AI prompts

---

## Escalation Workflow

```
User Conversation
      │
      ▼
Trigger Detected (auto or manual)
      │
      ▼
Context Snapshot Created
  - Full conversation transcript
  - Detected intent + confidence
  - Sentiment timeline
  - User profile and tier
      │
      ▼
Routing Engine
  - Match topic to agent specialty
  - Check agent availability and queue depth
  - Apply SLA rules by account tier
      │
      ▼
Agent Assigned
  - Warm handoff message sent to user
  - Agent receives context briefing card
      │
      ▼
Human Resolution or Re-automation
```

---

## Context Preservation

All escalations carry a **handoff payload** to the receiving agent:

```json
{
  "escalation_id": "esc_8f3a2b",
  "trigger": "sentiment_decline",
  "session_id": "sess_abc123",
  "user_id": "usr_78x",
  "account_tier": "premium",
  "conversation_summary": "User frustrated about delayed refund; 3 turns, declining sentiment.",
  "sentiment_trend": "declining",
  "last_intent": "refund_status",
  "confidence": 0.38,
  "recommended_action": "check_order_system and offer courtesy credit",
  "transcript_url": "https://internal.guide-platform/transcripts/esc_8f3a2b"
}
```

Agents never start cold — they have the full picture before saying hello.

---

## SLA and Priority Routing

| Account Tier | Max Wait Time | Priority Level | Escalation Channel |
|-------------|---------------|----------------|--------------------|
| Standard | 10 minutes | Normal | Chat queue |
| Premium | 3 minutes | High | Dedicated queue |
| Enterprise | 60 seconds | Urgent | Direct agent pool |
| VIP / At-risk | Immediate | Critical | On-call agent |

---

## Warm Handoff Messaging

When escalating, the system sends a holding message to the user:

> "I'm connecting you with a specialist now. They'll have full context of our conversation so you won't need to repeat yourself. Estimated wait: **under 2 minutes**."

This message is dynamically updated with real-time queue estimates.

---

## Post-Escalation Feedback Loop

After every escalation:
1. Agent logs resolution outcome
2. System tags root cause (AI failure, policy limit, user preference)
3. Data feeds back into intent and sentiment model training
4. Escalation rate tracked per channel, agent, and intent type

High-frequency escalation triggers are flagged for **automated flow improvement reviews**.

---

## Re-Automation After Escalation

Once a human resolves the issue, the system can:
- Re-engage the user with a satisfaction survey
- Offer to complete remaining tasks via AI (e.g., "Shall I also check your other open orders?")
- Flag the account for proactive outreach if churn risk is detected

---

## Related Pages
- [Understanding-Sentiment](Understanding-Sentiment) — Sentiment scoring that drives escalation
- [Intent-Detection](Intent-Detection) — Low-confidence intents that trigger escalation
- [Agent-Roles](Agent-Roles) — Who receives escalated conversations
- [API-Reference](API-Reference) — `POST /escalations` endpoint documentation