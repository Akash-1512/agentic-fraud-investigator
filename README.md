# Agentic Fraud Investigator

A multi-agent AI system for **fraud investigation** — not detection.
The system triages transaction alerts, retrieves relevant fraud typologies and compliance rules, drafts a structured investigation note with citations, and escalates ambiguous or high-risk cases to a human reviewer.

> **Project status:** Phase 1 (Project & Dataset Selection) — complete.

## Problem

Fraud operations teams receive large volumes of transaction alerts daily. Many are false positives, but each one still needs documented clearance. Analysts spend significant time on routine cases while genuine fraud waits. This project builds an assistant that compresses time-per-routine-case while preserving full human authority over consequential decisions.

Full problem statement and scope: [`docs/requirements.md`](docs/requirements.md).

## Who it's for

- **Priya — Tier 1 Fraud Analyst.** Receives a draft investigation note per alert, with cited evidence.
- **Rajesh — Tier 2 Senior Investigator / QA Lead.** Full traceability of every AI decision, structured outputs, repeatable evaluation.

Full personas: [`docs/personas.md`](docs/personas.md).

## What it does

1. Classifies the analyst's intent and routes to the right agent path.
2. Pulls the transaction and computes risk-relevant features from available fields.
3. Retrieves relevant fraud typologies and regulatory guidance from a curated 18-document corpus, with re-ranking and metadata filters.
4. Produces a risk score and a structured investigation note with citations.
5. Escalates to a human reviewer when risk or uncertainty is high.
6. Traces every run end-to-end for audit.

## Architecture (planned)

Eight agents on a LangGraph state machine: Supervisor, Intent Detection, Transaction Analyzer, Regulation RAG, Risk Scorer, Investigation Writer, HITL, Evaluator. Detailed diagram and component breakdown come in Phase 2.

## Data

- **Structured data:** Sparkov-generated credit card transactions (Kaggle: `kartik2112/fraud-detection`). Synthetic, behavior-modeled. Chosen for interpretable features that support narrative investigation notes; rationale in [`docs/design_decisions.md`](docs/design_decisions.md) (DD-002).
- **RAG corpus:** 18 public documents across six categories — card security standards (PCI-DSS), regulatory guidance (FFIEC, CFPB, FinCEN), cybersecurity frameworks (NIST, MITRE ATT&CK), international typology reports (FATF, Europol), threat-trend reports (Verizon DBIR, APWG, FTC), and card network rules (Visa, Mastercard). Manifest: [`data/documents/manifest.json`](data/documents/manifest.json).

Source documents are **not committed to this repository**. A download script and SHA-verified manifest will be added in Phase 3.

## Planned Tech Stack

- Python 3.11
- LangGraph for agent orchestration; LangChain for loaders, splitters, retrievers
- OpenAI as the LLM, behind a provider abstraction
- Pydantic v2 for all structured outputs
- ChromaDB as the vector store
- BGE re-ranker
- FastAPI service layer, optional Streamlit UI
- RAGAS, DeepEval, LangSmith for evaluation and tracing
- pytest, ruff, structlog

Dependencies are added phase-by-phase. No `pip install` is needed at the Phase 1 milestone.

## Setup

```bash
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1     # Windows PowerShell
python app/main.py
```

## Documentation

- [`docs/requirements.md`](docs/requirements.md) — problem statement, scope, functional and non-functional requirements
- [`docs/personas.md`](docs/personas.md) — user personas
- [`docs/design_decisions.md`](docs/design_decisions.md) — architecture decision record
- [`docs/architecture.md`](docs/architecture.md) — system design (Phase 2)
- [`docs/evaluation.md`](docs/evaluation.md) — evaluation methodology (Phase 14)

## Branch model

`main` (stable) ← `develop` (integration) ← `feature/*`. Conventional Commits.