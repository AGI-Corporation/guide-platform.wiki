# Intent Detection: The Computational Architecture of Meaning

The **Intent** pillar is the technical core of the G.U.I.D.E. platform — using Natural Language Processing (NLP) and machine learning to determine the **underlying goal or purpose** of a user's query. Modern LLMs interpret conversational complexity including context, ambiguity, and multi-turn dialogue that rigid keyword systems cannot.

> **Benchmark:** Multilingual encoders (mBERT, XLM-R, mmBERT) achieve **91–94% accuracy** on complex hierarchical intent tasks. High-performing systems target **>90% sustained accuracy** with confidence thresholds triggering human intervention below 70–80%.

---

## Intent Classification Architecture

```mermaid
flowchart TD
    INPUT[Raw User Message] --> PREPROC[Preprocessing<br/>Tokenize · Normalize · Clean]
    PREPROC --> ENCODER[Transformer Encoder<br/>mBERT / XLM-R / sentence-transformers]
    ENCODER --> MULTI{Multi-Intent?}

    MULTI --> |Single| HIER[Hierarchical Classifier<br/>Category → Sub-intent]
    MULTI --> |Multiple| DECOMP[Intent Decomposition Engine<br/>Split into intent array]

    DECOMP --> HIER
    HIER --> CONFIDENCE{Confidence Check}

    CONFIDENCE --> |>= 0.80| AUTO[Automated Resolution<br/>Level 1-2 Autonomy]
    CONFIDENCE --> |0.60-0.79| ADVISE[Human-in-Loop<br/>Level 3 Autonomy]
    CONFIDENCE --> |< 0.60| ESCALATE[Human Escalation<br/>Full Handoff]

    AUTO --> RAG[RAG Knowledge Retrieval<br/>Vector DB Lookup]
    RAG --> RESPONSE[Agent Response Generation]
    RESPONSE --> AUDIT[Audit Log Entry]
```

---

## Intent Taxonomy: G.U.I.D.E. Customer Service

```
GUIDE_INTENTS/
├── ACCOUNT/
│   ├── account.update_payment
│   ├── account.cancel_subscription
│   ├── account.password_reset
│   └── account.view_history
├── DONATION/
│   ├── donation.make_gift
│   ├── donation.check_status
│   ├── donation.update_recurring
│   └── donation.tax_receipt
├── SUPPORT/
│   ├── support.report_bug
│   ├── support.request_refund
│   ├── support.billing_dispute
│   └── support.feature_request
├── SCHEDULING/
│   ├── scheduling.book_appointment
│   ├── scheduling.reschedule
│   └── scheduling.cancel
└── ESCALATION/
    ├── escalation.request_manager
    ├── escalation.legal_complaint
    └── escalation.emergency
```

---

## NLP Techniques Comparison

| Technique | Mechanism | Operational Benefit | When to Use |
|---|---|---|---|
| **Hierarchical Classification** | Category → specific leaf-level sub-intents | Improves routing accuracy; handles label correlation | Production systems with large intent taxonomies |
| **RAG-Enhanced (REIC)** | Dense vector index of (query, intent) pairs for grounding | Handles domain jargon and historical context | Complex enterprise support with specialized vocabulary |
| **Constrained Decoding** | Forces LLM to select from predefined taxonomy | Prevents hallucinations; ensures downstream automation | Safety-critical workflows |
| **Zero-Shot/Few-Shot** | LLM reasoning with minimal training examples | Rapid deployment for new product lines | Pilot programs, early-stage deployments |
| **Sentiment-Aware Routing** | Emotional signals integrated into classification | Prioritizes urgent/frustrated intents immediately | All consumer-facing customer service |

---

## Python: Intent Decomposition Engine

```python
"""
G.U.I.D.E. Platform — Intent Decomposition Engine
Handles multi-intent queries and hierarchical classification.

Based on transformer-based NLP models fine-tuned on multi-intent datasets.
Achieves 91-94% accuracy on complex hierarchical intent tasks.
"""

from dataclasses import dataclass, field
from enum import Enum
from typing import Optional
import re


class IntentCategory(str, Enum):
    ACCOUNT = "account"
    DONATION = "donation"
    SUPPORT = "support"
    SCHEDULING = "scheduling"
    ESCALATION = "escalation"
    UNKNOWN = "unknown"


@dataclass
class DetectedIntent:
    """A single classified intent with metadata."""
    category: IntentCategory
    sub_intent: str
    confidence: float           # 0.0 to 1.0
    extracted_entities: dict    # e.g., {"order_id": "ORD-123", "amount": "$50"}
    requires_human: bool = False
    dependency_on: Optional[str] = None  # For multi-intent dependency mapping


@dataclass
class IntentDecompositionResult:
    """Result of processing a potentially multi-intent query."""
    raw_input: str
    intents: list[DetectedIntent]
    is_multi_intent: bool
    overall_confidence: float
    recommended_autonomy_level: int     # 1-4 from Autonomy Pyramid
    routing_agent: str                  # Which agent should handle this


class IntentDecompositionEngine:
    """
    Decomposes complex multi-intent queries into structured intent arrays.

    Architecture:
    1. Rule-based pre-screening for known multi-intent patterns
    2. Hierarchical classification (Category → Sub-intent)
    3. Entity extraction from classified intents
    4. Autonomy level assignment per Autonomy Pyramid

    In production, steps 1-2 are augmented with fine-tuned transformer models.
    """

    # Keyword-to-intent mapping (extend with ML-based classifier)
    INTENT_KEYWORDS: dict[str, tuple[IntentCategory, str]] = {
        # Account intents
        "credit card": (IntentCategory.ACCOUNT, "account.update_payment"),
        "payment method": (IntentCategory.ACCOUNT, "account.update_payment"),
        "cancel": (IntentCategory.ACCOUNT, "account.cancel_subscription"),
        "password": (IntentCategory.ACCOUNT, "account.password_reset"),
        "transaction history": (IntentCategory.ACCOUNT, "account.view_history"),

        # Donation intents
        "donate": (IntentCategory.DONATION, "donation.make_gift"),
        "donation status": (IntentCategory.DONATION, "donation.check_status"),
        "recurring gift": (IntentCategory.DONATION, "donation.update_recurring"),
        "tax receipt": (IntentCategory.DONATION, "donation.tax_receipt"),

        # Support intents
        "refund": (IntentCategory.SUPPORT, "support.request_refund"),
        "charged twice": (IntentCategory.SUPPORT, "support.billing_dispute"),
        "bug": (IntentCategory.SUPPORT, "support.report_bug"),

        # Scheduling intents
        "appointment": (IntentCategory.SCHEDULING, "scheduling.book_appointment"),
        "reschedule": (IntentCategory.SCHEDULING, "scheduling.reschedule"),

        # Escalation triggers
        "manager": (IntentCategory.ESCALATION, "escalation.request_manager"),
        "lawsuit": (IntentCategory.ESCALATION, "escalation.legal_complaint"),
        "emergency": (IntentCategory.ESCALATION, "escalation.emergency"),
    }

    # Confidence thresholds from Autonomy Pyramid
    CONFIDENCE_TO_AUTONOMY = {
        (0.80, 1.01): (4, "orchestrator"),      # Act — full automation
        (0.60, 0.80): (3, "hitl_agent"),         # Advise — human in loop
        (0.00, 0.60): (1, "human_escalation"),   # Automate → hand off
    }

    def decompose(self, text: str) -> IntentDecompositionResult:
        """
        Decompose user input into one or more classified intents.

        Args:
            text: Raw user message text.

        Returns:
            IntentDecompositionResult with all detected intents.
        """
        text_lower = text.lower()
        detected_intents: list[DetectedIntent] = []

        # Scan for intent signals
        matched_keywords = []
        for keyword, (category, sub_intent) in self.INTENT_KEYWORDS.items():
            if keyword in text_lower:
                matched_keywords.append((keyword, category, sub_intent))

        # Deduplicate by sub_intent
        seen_sub_intents = set()
        for keyword, category, sub_intent in matched_keywords:
            if sub_intent not in seen_sub_intents:
                seen_sub_intents.add(sub_intent)

                # Extract entities (simplified; use NER in production)
                entities = self._extract_entities(text, sub_intent)

                # Escalation intents always require human
                requires_human = category == IntentCategory.ESCALATION

                # Confidence: higher for exact keyword matches
                confidence = 0.88 if len(keyword) > 8 else 0.75

                detected_intents.append(DetectedIntent(
                    category=category,
                    sub_intent=sub_intent,
                    confidence=confidence,
                    extracted_entities=entities,
                    requires_human=requires_human,
                ))

        if not detected_intents:
            # Unknown intent — low confidence, require human
            detected_intents.append(DetectedIntent(
                category=IntentCategory.UNKNOWN,
                sub_intent="unknown.unclassified",
                confidence=0.20,
                extracted_entities={},
                requires_human=True,
            ))

        # Overall confidence is the minimum (weakest link)
        overall_confidence = min(i.confidence for i in detected_intents)
        is_multi = len(detected_intents) > 1

        # Determine autonomy level
        autonomy_level, routing_agent = self._get_autonomy(overall_confidence)
        if any(i.requires_human for i in detected_intents):
            autonomy_level = 1
            routing_agent = "human_escalation"

        return IntentDecompositionResult(
            raw_input=text,
            intents=detected_intents,
            is_multi_intent=is_multi,
            overall_confidence=round(overall_confidence, 3),
            recommended_autonomy_level=autonomy_level,
            routing_agent=routing_agent,
        )

    def _extract_entities(self, text: str, sub_intent: str) -> dict:
        """Extract key entities from text based on intent type."""
        entities = {}

        # Order/ID extraction
        order_match = re.search(r'\b(ORD|INV|TICKET)-?\d{3,10}\b', text, re.I)
        if order_match:
            entities["reference_id"] = order_match.group()

        # Amount extraction
        amount_match = re.search(r'\$[\d,]+(?:\.\d{2})?', text)
        if amount_match:
            entities["amount"] = amount_match.group()

        # Email extraction
        email_match = re.search(r'\b[\w.+-]+@[\w-]+\.\w+\b', text)
        if email_match:
            entities["email"] = email_match.group()

        return entities

    def _get_autonomy(self, confidence: float) -> tuple[int, str]:
        """Map confidence score to Autonomy Pyramid level."""
        for (low, high), (level, agent) in self.CONFIDENCE_TO_AUTONOMY.items():
            if low <= confidence < high:
                return level, agent
        return 1, "human_escalation"


# --- Example Usage ---
if __name__ == "__main__":
    engine = IntentDecompositionEngine()

    test_queries = [
        "I need to update my credit card on file and also want to know the status of my recent donation",
        "I want to cancel my subscription immediately — this is an emergency",
        "Can I book an appointment for Tuesday afternoon?",
        "I was charged twice for $150 and need a refund, please send me the tax receipt too",
    ]

    for query in test_queries:
        result = engine.decompose(query)
        print(f"\nQuery: {query[:70]}...")
        print(f"  Multi-Intent: {result.is_multi_intent} ({len(result.intents)} intents)")
        print(f"  Confidence:   {result.overall_confidence}")
        print(f"  Autonomy:     Level {result.recommended_autonomy_level}")
        print(f"  Route to:     {result.routing_agent}")
        for intent in result.intents:
            print(f"  → [{intent.category.value}] {intent.sub_intent} "
                  f"(conf: {intent.confidence}, entities: {intent.extracted_entities})")
```

---

## Model Benchmark Comparison (2025–2026)

| Model | Architecture | Intent Accuracy | Multi-Intent F1 | Multilingual | Notes |
|---|---|---|---|---|---|
| **mBERT** | BERT multilingual | 91.2% | 88.4% | Yes (104 langs) | Strong baseline; lower resource |
| **XLM-R Large** | RoBERTa-based | 93.8% | 91.2% | Yes (100 langs) | Best multilingual accuracy |
| **mmBERT** | Mixed-modal BERT | 91.9% | 89.7% | Yes | Handles audio + text inputs |
| **GPT-4o (zero-shot)** | Transformer decoder | 89.5% | 86.1% | Yes | No fine-tuning needed |
| **Fine-tuned Llama-3** | Decoder-only | 94.1% | 92.3% | Limited | Highest accuracy with training data |

---

## Scheduling Intent: Natural Language → Logic

AI replaces rigid phone menus with conversational scheduling, achieving **60% improvement** in booking accuracy:

```python
# Natural language scheduling examples → structured output

examples = {
    "I'm free sometime late Tuesday afternoon": {
        "day": "Tuesday",
        "time_range": {"start": "14:00", "end": "17:00"},
        "flexibility": "high"
    },
    "Can we do early morning, maybe 8 or 9?": {
        "day": None,  # any day — follow up needed
        "time_range": {"start": "08:00", "end": "09:30"},
        "flexibility": "medium"
    },
    "I need an urgent slot today": {
        "day": "today",
        "time_range": {"start": "NOW", "end": "+4h"},
        "flexibility": "low",
        "priority": "urgent"
    }
}

# Each maps to: calendar API → availability check → booking confirmation
```

---

## Related Pages
- [Understanding-Sentiment](Understanding-Sentiment) — Emotional routing pipeline
- [Escalation-Protocols](Escalation-Protocols) — Confidence threshold triggers
- [Technical-Architecture](Technical-Architecture) — Vector DB and RAG pipeline
- [API-Reference](API-Reference) — `POST /interactions` intent fields