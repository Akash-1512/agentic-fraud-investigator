# Design Decisions

This document records the key design decisions made during the development of the agentic fraud investigator, with the reasoning behind each. New decisions are appended at the bottom with their date and the phase in which they were made.

## DD-001: Project framing — investigation assistant, not fraud detector
**Date:** 2026-05-13
**Phase:** 1

The system is designed to assist fraud analysts in investigating transaction alerts, not to act as a primary fraud detection model. Fraud detection (binary classification of transactions as fraudulent or not) is well served by existing rule engines and ML models. The gap in the workflow is the *investigation* step — the analyst's process of looking at a flagged transaction, gathering relevant context (typologies, rules, history), and writing a clearance or escalation note.

**Implication:** The primary output of the system is a structured investigation note, not a fraud score. A fraud score is one input to that note. Every architectural decision (multi-agent pipeline, RAG corpus, HITL flow, structured outputs) follows from this framing.

## DD-002: Dataset — Sparkov synthetic transactions
**Date:** 2026-05-13
**Phase:** 1

**Decision:** Use the Sparkov-generated credit card transactions dataset (Kaggle: `kartik2112/fraud-detection`) as the structured data source.

**Alternatives considered**

- *Kaggle ULB Credit Card Fraud Detection (Dal Pozzolo et al.)* — Real anonymized European card data, but features are PCA-transformed (V1–V28), making them unsuitable for narrative investigation notes. An investigation agent cannot say "this transaction occurred 1,200 miles from the cardholder's home" when the only available features are anonymized principal components.
- *IEEE-CIS Fraud Detection (Vesta, 2019 Kaggle competition)* — Larger and richer than ULB, with semi-real columns. Rejected due to heavy feature masking and missingness; the time cost of understanding the obfuscated feature dictionary outweighs the project's learning value.

**Rationale for Sparkov**

- Interpretable features (`merchant`, `category`, `amt`, `city`, `state`, `lat`, `long`, `dob`, `job`) enable narrative investigation notes.
- Cardholder geography vs merchant geography enables distance-based features.
- Clean schema, low missingness, fast time-to-first-agent.
- Synthetic origin is defensible: real card-level data cannot be released publicly under PCI-DSS Requirement 3, so behavior-modeled synthetic data is the industry-standard training source for assistants of this kind.

## DD-003: RAG corpus — 18 documents across six categories
**Date:** 2026-05-13
**Phase:** 1

**Decision:** The RAG corpus contains 18 public documents organized into six categories: standards (2), regulation (4), framework (5), advisory (1), threat report (4), network rules (2). Full list in `data/documents/manifest.json`.

**Rationale for size and breadth**

- 18 sits within the project target of 15–20.
- Six categories provide natural metadata facets (`document_type`, `issuing_authority`, `jurisdiction`) for filtered retrieval in Phase 6.
- Multi-category corpus exercises the re-ranker meaningfully; a single-category corpus would not.
- The mix balances technical (PCI-DSS, NIST), regulatory (FFIEC, CFPB, FinCEN), international (FATF, Europol), threat-intelligence (DBIR, APWG), and operational (Visa, Mastercard) sources, which mirrors the breadth a real fraud investigator works across.

## DD-004: Document distribution — manifest plus download script, no PDFs in Git
**Date:** 2026-05-13
**Phase:** 1

**Decision:** Source documents are not committed to this repository. `data/documents/manifest.json` records each document's canonical name, issuer, version, license, source URL, and SHA-256 hash. A `scripts/download_corpus.py` (built in Phase 3) fetches them at setup time.

**Rationale**

- Several documents (PCI-DSS standards, FFIEC handbooks, vendor reports, network rules) have redistribution terms that do not permit re-hosting on a third-party Git repository.
- Hash-verified downloads pin a specific document version, so the ingestion pipeline is reproducible across machines and over time.
- Repository size stays small.

**Trade-off:** Initial setup requires running the download script and, for two documents (Verizon DBIR, APWG), manually registering and downloading. The README documents this.

## DD-005: Observability — LangSmith primary, local JSONL fallback
**Date:** 2026-05-13
**Phase:** 1

**Decision:** Tracing is required for 100% of runs (NFR-5). The default backend is LangSmith. A local structured logging path (JSONL files under `data/traces/`) is the fallback when LangSmith credentials are unavailable.

**Rationale:** Auditability is a hard requirement from the Tier 2 persona. Coupling the requirement to a single SaaS vendor is fragile. The fallback ensures the system remains testable and auditable in any environment, including offline.

**Trace contents (both backends):** input, output, retrieved chunk IDs, agent path, model name, prompt version, latency, token usage, error state.