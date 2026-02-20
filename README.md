# Values Guardrails

**Pre-execution enforcement for product values, behavioral coherence, and therapeutic integrity in AI-assisted applications.**

---

## The Problem

Every AI guardrails framework focuses on **safety**: preventing toxicity, bias, hallucination, data leakage, and prompt injection.

None of them address **values**: ensuring AI-generated content is faithful to your product's purpose, identity model, and behavioral design.

Safety guardrails ask: *"Is this harmful?"*
Values guardrails ask: *"Is this right for us?"*

## Why This Matters

An AI health assessment generates the word "patient." It's medically accurate. Zero toxicity. Perfectly safe.

But the product exists to transform people from patients into investigators of their own condition. "Patient" undermines the entire therapeutic model. No safety guardrail catches this.

Values guardrails catch it — **before** it reaches the user.

## Architecture

```
User Request
     ↓
┌─────────────────────┐
│  Pre-Execution Hook  │  ← Values check BEFORE delivery
│  (Identity Arc)      │
│  (Forbidden Language) │
│  (Behavioral Frame)  │
└─────────────────────┘
     ↓ pass/fail
┌─────────────────────┐
│  AI Generation       │
└─────────────────────┘
     ↓
┌─────────────────────┐
│  Post-Execution Hook │  ← Validation AFTER generation
│  (Coherence Check)   │
│  (Values Alignment)  │
└─────────────────────┘
     ↓
User Receives Content
```

### Four Layers

1. **Pre-Execution Value Interception** — Enforce values constraints *before* content generation, not after. Post-execution filtering is insufficient for therapeutic contexts where the wrong framing can undermine weeks of behavioral progress.

2. **Federated Values Distribution** — 77+ domain-specific guidance files loaded on-demand. Ethics as microservices, not monolith.

3. **Self-Healing Values Architecture** — Transcript mining surfaces candidate rules from real conversations. Human review → deployment. Based on informal periodic spot-checks, detection improved from roughly ~60% to ~90%+ over six months. [Note: exact percentages are estimates based on informal review, not systematic instrumentation — confirm against hook logs before citing in academic publications.]

4. **Cross-Domain Value Coherence** — Identical values enforced across assessment content, developer tooling, operational procedures, and user-facing output.

## Key Concepts

| Concept | Description |
|---------|-------------|
| **Values Guardrails** | Pre-execution enforcement for product values — distinct from safety guardrails |
| **Forbidden Language Taxonomy** | Explicit list of words/phrases that violate product values (e.g., "patient," "sufferer," "cure") |
| **Lazy-Loaded Ethical Guidance** | On-demand loading of domain-specific values rules |
| **Transcript-Driven Learning** | Mining AI conversation transcripts for values violations to generate new rules |

## Prior Art & Positioning

This work builds on existing AI governance frameworks while addressing a gap none of them cover:

| Framework | Focus | Values Coverage |
|-----------|-------|----------------|
| EU AI Act | Regulatory compliance | ❌ None |
| NIST AI RMF | Risk management | ❌ None |
| Constitutional AI (Anthropic) | Training-level alignment | ❌ None (product-level) |
| Agno Framework | Pre/post hooks for safety | ❌ Safety only |
| McKinsey Taxonomy | 5 guardrail types | ❌ All safety-focused |
| **Values Guardrails** | **Product values, behavioral coherence** | **✅ Core focus** |

## Use Cases

- **Health assessments** — Maintain empowerment framing, prevent medical jargon, enforce identity transformation language
- **Educational products** — Ensure content matches pedagogical philosophy, not just accuracy
- **Therapeutic applications** — Protect treatment models from AI-generated content that contradicts clinical approach
- **Brand-sensitive applications** — Enforce brand voice beyond tone (values, not just style)

## Publications

- [Beyond Safety: Why Your AI Needs Values Guardrails, Not Just Safety Rails](#) — HackerNoon/TDS (forthcoming)
- [Verriclear Conceptual Glossary](docs/glossary.md) — Definitions of all key terms

## Status

🚧 **Active development.** This repository contains the architectural documentation and reference implementation for values guardrails as described in the publication above. Production implementation runs as part of the [Migraine Commander](https://github.com/verriclear/migraine-commander) assessment platform.

## Contributing

This is early-stage work defining a new category. If you're building AI applications where product values matter — not just safety — we'd love to hear from you. Open an issue to start a conversation.

## License

MIT

---

*Values Guardrails is a project of [Verriclear](https://verriclear.com). The conceptual framework was first published in February 2026.*
