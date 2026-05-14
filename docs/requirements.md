# Requirements

## Problem Statement

A retail bank's fraud operations team may receive hundreds of transaction alerts per analyst per shift from rule-based and machine-learning detection systems. Many of these alerts are false positives, forcing analysts to spend significant time on routine review and documentation. Backlog grows, true fraud cases sit unworked longer than they should, and customer dispute resolution slips.

This project builds an AI-assisted fraud investigation system that triages incoming transaction alerts, retrieves relevant fraud typologies and regulatory guidance, produces a structured investigation note with cited evidence, and escalates only ambiguous or high-risk cases to human reviewers. The goal is to compress time-per-routine-case while preserving full human authority over consequential decisions.

### In scope

- Card-present and card-not-present transaction alerts.
- Single-transaction and short-sequence patterns.
- Drafting of analyst-readable investigation notes.
- RAG-based citation of typologies and rules from the curated public-document corpus.
- HITL escalation.
- Full traceability of every agent decision.

### Out of scope

- Account-takeover investigations requiring login/session data.
- AML/SAR drafting (separate workflow).
- Real-time inline blocking decisions (the system drafts; it does not block).
- Payment authorization replacement.
- Customer-facing chat.
- Real customer PII handling.
- Production banking system integration.
- Any decision that legally or operationally requires a regulated human signoff.

## Functional Requirements

The system shall:

1. Accept a transaction alert (single or batch) and return a structured investigation result.
2. Classify the user's intent (investigate alert, ask question, run report, follow-up, out-of-scope) and route accordingly.
3. Compute risk-relevant features available from the dataset, such as amount patterns, time-of-day, transaction velocity, merchant/category indicators, distance-like features where available, and anomaly signals.
4. Retrieve relevant chunks from the 18-document corpus using semantic search, metadata filters, and a re-ranker.
5. Produce a risk score in {LOW, MEDIUM, HIGH, CRITICAL} with a calibrated confidence value.
6. Generate an investigation note containing: alert summary, key observations, typology match with citation, recommended action, residual uncertainty.
7. Escalate cases to HITL when risk is HIGH or CRITICAL, when confidence falls below threshold, when the typology match is ambiguous, or when retrieval returned no high-quality evidence.
8. Maintain conversation memory within a session for follow-up questions.
9. Expose a FastAPI endpoint for programmatic use and a Streamlit UI for analyst use.
10. Be evaluatable end-to-end against a curated gold set using RAGAS, DeepEval, and an LLM-as-judge pipeline.

## Non-Functional Requirements

| ID | Requirement | Target | Notes |
|----|---|---|---|
| NFR-1 | Latency — single-alert investigation, end-to-end | p50 < 8s, p95 < 15s | One of the two hardest targets; requires routing optimization, retrieval caching, tight prompts |
| NFR-2 | Faithfulness — answers grounded in retrieved context | RAGAS faithfulness ≥ 0.85 on gold set | Approached iteratively; initial passes likely below target |
| NFR-3 | Citation precision — every regulation citation resolves to a real chunk | 100% — non-negotiable | Validated in the evaluation pipeline; false citations destroy analyst trust |
| NFR-4 | HITL escalation rate | 25–40% of cases | Below 25% suggests overconfidence; above 40% suggests low system utility |
| NFR-5 | Observability — every run captured end-to-end | 100% of runs traceable | LangSmith preferred; local JSONL logging fallback. Trace must include input, output, retrieved chunk IDs, agent path, model name, prompt version, latency, token usage, error state |
| NFR-6 | Cost per investigation | < $0.10 per investigation on `gpt-4o-mini`-class models | Forces explicit token tracking and prompt optimization in Phase 16 |

### Known-hard NFRs

- **NFR-1 (Latency):** Multi-agent pipeline + retrieval + re-ranking + multiple LLM calls compounds. Hitting p95 < 15s will require deliberate optimization.
- **NFR-2 (Faithfulness) and NFR-3 (Citation precision):** Combining structured transaction signals with regulatory text creates surfaces where the model may over-claim. NFR-3 is non-negotiable; NFR-2 will be approached iteratively after evaluation.