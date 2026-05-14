# User Personas

The agentic fraud investigator is designed around two primary users. Every agent and feature in the system should be traceable back to a need expressed by one of these personas.

## Priya — Tier 1 Fraud Analyst

**Age:** 26
**Experience:** ~2 years on a fraud operations desk at a mid-sized retail bank.
**Role:** Works incoming alert queues from the bank's rules engine and ML scorer. For each alert, decides: dismiss as false positive, escalate to Tier 2, or initiate customer contact.

**Pain**

- A large fraction of her queue is obvious false positives, but each one still needs documented clearance.
- Writing clearance notes is repetitive but cannot be skipped — every decision must be justified for QA.
- True-fraud cases sit waiting while she clears routine items.

**Wants**

- A draft investigation note for each alert that she can edit and approve, rather than write from scratch.
- A clear "this one needs your judgment" flag on the cases that genuinely need her brain.
- Clear evidence links for every claim in the draft, so she can confidently explain to her supervisor *why* she cleared or escalated.

**Does not want**

- An AI that auto-clears alerts without her sign-off.
- An AI that fabricates a regulation citation she then has to defend in QA.

**Architectural implications:** Investigation Writer Agent (drafting); HITL Agent (judgment flag); structured outputs with citation IDs (evidence links).

## Rajesh — Tier 2 Senior Investigator / QA Lead

**Age:** 38
**Experience:** ~8 years in financial crime; owns Tier 2 review and QA across the team.
**Role:** Reviews every Tier 1 escalation, signs off on consequential actions (chargebacks, card blocks, customer outreach), and runs sampled QA on Tier 1 clearances.

**Pain**

- He cannot manually audit every Tier 1 decision; he depends on samples and customer complaints.
- Introducing AI to Tier 1 makes the audit problem worse — he needs to know *why* the assistant said what it said, not just *what* it said.
- He needs to defend the team's accuracy to his director using metrics, not anecdotes.

**Wants**

- Full traceability of every AI decision: retrieved documents, prompt version, model, intermediate agent outputs.
- Structured outputs he can filter and aggregate.
- An evaluation pipeline that produces metrics he can show his director.
- Repeatable QA review — the ability to re-run the same gold set across prompt or model versions and see comparative performance.

**Does not want**

- A black-box recommendation engine.
- A system that changes silently when a prompt or model is updated.

**Architectural implications:** LangSmith tracing and JSONL fallback (NFR-5); Pydantic structured outputs everywhere; Evaluator Agent with RAGAS, DeepEval, LLM-as-judge; prompt versioning (Phase 16); pinned model versions in config.