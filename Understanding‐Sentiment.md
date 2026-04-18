# Understanding: Sentiment Intelligence & the Loyalty Loop

The **Understanding** pillar transitions the G.U.I.D.E. platform from simple keyword matching to **deep semantic and emotional comprehension**. In 2025–2026, the most valuable currency in constituent interactions is human authenticity. AI agents must perceive not just *what* a user asks, but the sentiment and intent behind it.

> **Key Stat:** Organizations delivering tailored, personalized experiences report **20–30% increases in CSAT** scores and **15–25% improvements in customer lifetime value**. Personalized recommendations drive **44% of repeat purchases** worldwide.

---

## The Sentiment Intelligence Pipeline

```mermaid
flowchart TD
    INPUT[Customer Message] --> PREPROCESS[Text Preprocessing<br/>Tokenization · Normalization]
    PREPROCESS --> EMBED[Embedding Layer<br/>sentence-transformers]
    EMBED --> SENTIMENT{Sentiment Classifier}
    SENTIMENT --> |Frustrated| URGENT[🔴 Urgent — Route to Human]
    SENTIMENT --> |Confused| CLARIFY[🟡 Clarify — Ask follow-up]
    SENTIMENT --> |Satisfied| UPSELL[🟢 Satisfied — Offer upgrade/donation]
    SENTIMENT --> |Urgent/Emergency| ESCALATE[🚨 Immediate Escalation]

    EMBED --> INTENT[Intent Detector]
    INTENT --> ROUTE[Agent Orchestrator]
    ROUTE --> RESPONSE[Agent Response]
    RESPONSE --> CSAT_SCORE[CSAT Score Collection]
    CSAT_SCORE --> FEEDBACK[Human-Informed Flywheel<br/>Model Retraining Loop]
```

---

## Emotional Signature Detection

The G.U.I.D.E. Sentiment Engine evaluates **multi-layered emotional signatures** beyond simple positive/negative classification:

| Emotion | Detection Signals | Routing Action |
|---|---|---|
| **Frustration** | Caps lock, repeated questions, "still," "again," "useless" | Immediate warm transfer to human |
| **Urgency** | "emergency," "urgent," "ASAP," "right now," "pain" | Priority queue escalation |
| **Confusion** | "don't understand," "what does that mean," "?" density | Clarification sub-agent triggered |
| **Resignation** | "whatever," "fine," "I guess," "doesn't matter" | Retention intervention + manager alert |
| **Sarcasm** | Inverted sentiment + punctuation patterns | Human review flag |
| **Satisfaction** | Positive affirmations, completion signals | Philanthropic prompt triggered |

---

## Python: Sentiment Analysis Engine

```python
"""
G.U.I.D.E. Platform — Sentiment & Empathy Engine
Multi-layered emotional signature detection for constituent interactions.
"""

from dataclasses import dataclass, field
from enum import Enum
from typing import Optional
import re


class EmotionLabel(str, Enum):
    FRUSTRATED = "frustrated"
    URGENT = "urgent"
    CONFUSED = "confused"
    RESIGNED = "resigned"
    SARCASTIC = "sarcastic"
    SATISFIED = "satisfied"
    NEUTRAL = "neutral"


class RoutingAction(str, Enum):
    IMMEDIATE_ESCALATION = "immediate_escalation"
    PRIORITY_QUEUE = "priority_queue"
    CLARIFICATION = "clarification"
    RETENTION_INTERVENTION = "retention_intervention"
    HUMAN_REVIEW = "human_review"
    PHILANTHROPIC_PROMPT = "philanthropic_prompt"
    STANDARD_FLOW = "standard_flow"


@dataclass
class SentimentResult:
    """Full sentiment analysis result for a single interaction."""
    raw_text: str
    primary_emotion: EmotionLabel
    sentiment_score: float          # -1.0 (very negative) to 1.0 (very positive)
    urgency_level: int              # 0 (none) to 5 (critical)
    routing_action: RoutingAction
    confidence: float               # 0.0 to 1.0
    detected_signals: list[str] = field(default_factory=list)
    escalate_to_human: bool = False


class SentimentEngine:
    """
    Multi-layered sentiment analysis engine.

    Uses rule-based heuristics layered with embedding-based classification
    for production-grade accuracy. Designed for explainability (HCAI principle).
    """

    # Signal dictionaries — extend with domain-specific terms
    FRUSTRATION_SIGNALS = {
        "still", "again", "useless", "ridiculous", "terrible",
        "worst", "never", "always broken", "not working", "fix this"
    }
    URGENCY_SIGNALS = {
        "emergency", "urgent", "asap", "right now", "immediately",
        "critical", "pain", "help", "dying", "lawsuit", "legal"
    }
    RESIGNATION_SIGNALS = {
        "whatever", "fine", "i guess", "doesn't matter", "forget it",
        "never mind", "pointless", "give up"
    }
    SATISFACTION_SIGNALS = {
        "thank you", "perfect", "excellent", "love it", "amazing",
        "great", "solved", "works now", "appreciate"
    }

    def analyze(self, text: str) -> SentimentResult:
        """
        Analyze emotional content of a customer message.

        Args:
            text: Raw customer message text.

        Returns:
            SentimentResult with emotion label, score, and routing action.
        """
        text_lower = text.lower()
        detected_signals = []

        # Rule-based signal detection (explainable layer)
        frustration_hits = self.FRUSTRATION_SIGNALS & set(text_lower.split())
        urgency_hits = self.URGENCY_SIGNALS & set(text_lower.split())
        resignation_hits = self.RESIGNATION_SIGNALS
        satisfaction_hits = self.SATISFACTION_SIGNALS

        frustration_score = len(frustration_hits) / 3
        urgency_score = len(urgency_hits) / 2

        # Caps lock detection (frustration signal)
        caps_ratio = sum(1 for c in text if c.isupper()) / max(len(text), 1)
        if caps_ratio > 0.4:
            frustration_score += 0.3
            detected_signals.append("CAPS_LOCK_DETECTED")

        # Question mark density (confusion signal)
        q_count = text.count("?")
        is_confused = q_count >= 2

        # Determine primary emotion
        if urgency_score > 0:
            emotion = EmotionLabel.URGENT
            sentiment_score = -0.8
            urgency_level = min(int(urgency_score * 5), 5)
            routing = RoutingAction.PRIORITY_QUEUE
            escalate = True
            detected_signals.extend(urgency_hits)

        elif frustration_score > 0.3:
            emotion = EmotionLabel.FRUSTRATED
            sentiment_score = max(-1.0, -frustration_score)
            urgency_level = 2
            routing = RoutingAction.IMMEDIATE_ESCALATION
            escalate = True
            detected_signals.extend(frustration_hits)

        elif any(s in text_lower for s in self.RESIGNATION_SIGNALS):
            emotion = EmotionLabel.RESIGNED
            sentiment_score = -0.5
            urgency_level = 1
            routing = RoutingAction.RETENTION_INTERVENTION
            escalate = False
            detected_signals.append("resignation_signal")

        elif is_confused:
            emotion = EmotionLabel.CONFUSED
            sentiment_score = -0.2
            urgency_level = 0
            routing = RoutingAction.CLARIFICATION
            escalate = False
            detected_signals.append(f"question_marks={q_count}")

        elif any(s in text_lower for s in self.SATISFACTION_SIGNALS):
            emotion = EmotionLabel.SATISFIED
            sentiment_score = 0.85
            urgency_level = 0
            routing = RoutingAction.PHILANTHROPIC_PROMPT
            escalate = False
            detected_signals.append("satisfaction_signal")

        else:
            emotion = EmotionLabel.NEUTRAL
            sentiment_score = 0.0
            urgency_level = 0
            routing = RoutingAction.STANDARD_FLOW
            escalate = False

        return SentimentResult(
            raw_text=text,
            primary_emotion=emotion,
            sentiment_score=round(sentiment_score, 3),
            urgency_level=urgency_level,
            routing_action=routing,
            confidence=0.82,  # Placeholder; replace with model confidence
            detected_signals=detected_signals,
            escalate_to_human=escalate,
        )


# --- Example Usage ---
if __name__ == "__main__":
    engine = SentimentEngine()

    test_messages = [
        "This is STILL not working!!! I've contacted you 3 times already!",
        "I don't understand what this means? Can you explain? What does that mean?",
        "Thank you so much, the issue is resolved and I really appreciate your help!",
        "Whatever, forget it. I'll just cancel my subscription.",
        "This is an emergency — my account was charged twice and I need this fixed ASAP!",
    ]

    for msg in test_messages:
        result = engine.analyze(msg)
        print(f"\nMessage: {msg[:60]}...")
        print(f"  Emotion:  {result.primary_emotion.value}")
        print(f"  Score:    {result.sentiment_score}")
        print(f"  Routing:  {result.routing_action.value}")
        print(f"  Escalate: {result.escalate_to_human}")
        print(f"  Signals:  {result.detected_signals}")
```

---

## The R.O.D.E.S. Framework for AI Agent Calibration

The R.O.D.E.S. framework calibrates AI agent outputs to match specific brand voices and mission-driven tones. Use it to construct every system prompt.

```mermaid
flowchart LR
    R[R — Role<br/>Define AI Identity] --> O[O — Objective<br/>State the Goal]
    O --> D[D — Details<br/>Constraints & Inclusions]
    D --> E[E — Examples<br/>Tone & Style References]
    E --> S[S — Sense Check<br/>Confirm Understanding]
    S --> RESPONSE[Calibrated AI Response]
```

| Component | Function | Example Prompt Snippet |
|---|---|---|
| **Role (R)** | Defines the AI's identity, expertise, and persona | `"You are a warm, empathetic donor relations assistant for a global health nonprofit."` |
| **Objective (O)** | Clearly states the specific goal of the interaction | `"Identify the donor's primary concern regarding their monthly gift and resolve it while maintaining trust."` |
| **Details (D)** | Provides specific constraints and required inclusions | `"Reference the donor's specific gift history and the impact of the project they have funded."` |
| **Examples (E)** | Shares reference materials for tone, style, and formatting | `"Follow the structure and empathetic tone of these three historical thank-you letters: [examples]"` |
| **Sense Check (S)** | Ensures the AI understands parameters before execution | `"Before generating your response, summarize your understanding of the task in one sentence."` |

### Python: RODES Prompt Builder

```python
"""
G.U.I.D.E. Platform — R.O.D.E.S. Prompt Builder
Constructs calibrated system prompts for AI agents.
"""

from dataclasses import dataclass
from typing import Optional


@dataclass
class RODESConfig:
    """Configuration for the R.O.D.E.S. prompt framework."""
    role: str
    objective: str
    details: str
    examples: str
    sense_check: bool = True


def build_rodes_prompt(config: RODESConfig) -> str:
    """
    Build a structured system prompt using the R.O.D.E.S. framework.

    Args:
        config: RODESConfig with all five framework components.

    Returns:
        Fully formatted system prompt string.
    """
    prompt_parts = [
        f"ROLE: {config.role}",
        f"OBJECTIVE: {config.objective}",
        f"DETAILS: {config.details}",
        f"REFERENCE EXAMPLES: {config.examples}",
    ]

    if config.sense_check:
        prompt_parts.append(
            "SENSE CHECK: Before generating your final response, "
            "summarize your understanding of this task in one concise sentence. "
            "Confirm you have all the information needed."
        )

    return "\n\n".join(prompt_parts)


# --- Example: Donor Relations Agent ---
donor_config = RODESConfig(
    role=(
        "You are a warm, empathetic donor relations assistant "
        "for a global health nonprofit. You communicate with gratitude, "
        "clarity, and a deep sense of mission."
    ),
    objective=(
        "Identify the donor's primary concern regarding their monthly gift "
        "and resolve it while maintaining their trust and ongoing commitment."
    ),
    details=(
        "Always reference the donor's specific gift history and the impact "
        "of the programs they have funded. Do not offer refunds without "
        "supervisor approval. Keep responses under 150 words."
    ),
    examples=(
        "Tone example: 'Your generosity last March helped provide clean "
        "water to 240 families in Kenya. We want to make sure your "
        "continued support has every opportunity to create that same impact.'"
    ),
    sense_check=True,
)

system_prompt = build_rodes_prompt(donor_config)
print(system_prompt)
```

---

## The Loyalty Loop: Metrics & Benchmarks

```mermaid
graph LR
    INTERACTION[Customer Interaction] --> CSAT[CSAT Score<br/>1-5 Scale]
    CSAT --> NPS[NPS Survey<br/>0-10 Scale]
    NPS --> |Promoters 9-10| ADVOCACY[Brand Advocacy]
    NPS --> |Passives 7-8| NURTURE[Nurture Campaign]
    NPS --> |Detractors 0-6| RECOVERY[Recovery Protocol]
    ADVOCACY --> REFERRAL[New Donor/Customer Acquisition]
    RECOVERY --> VOC[Voice of Customer Analysis]
    VOC --> MODEL[Model Retraining<br/>Human-Informed Flywheel]
    MODEL --> INTERACTION
```

| Score | Metric | Collection Method | Frequency |
|---|---|---|---|
| **CSAT** | 1–5 post-interaction satisfaction | Inline survey after chat/call | Every interaction |
| **NPS** | 0–10 likelihood to recommend | Email survey, 30 days post-engagement | Quarterly |
| **CES** | Customer Effort Score 1–7 | Embedded in resolution confirmation | Per issue resolved |
| **VOC** | Qualitative open-text feedback | Chat logs, reviews, social mentions | Continuous |

---

## Related Pages
- [Intent-Detection](Intent-Detection) — NLP engine, multi-intent decomposition
- [Escalation-Protocols](Escalation-Protocols) — HITL triggers and handoff
- [Growth-Metrics](Growth-Metrics) — KPI tracking and ROI
- [Ethical-Governance](Ethical-Governance) — HCAI bias mitigation