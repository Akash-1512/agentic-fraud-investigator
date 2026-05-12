# Agentic Fraud Investigator

A professional multi-agent AI system for fraud alert investigation using LangGraph, RAG, structured transaction analysis, human-in-the-loop review, and LLM evaluation.

## Project Goal

Fraud operations teams receive thousands of transaction alerts daily. Many alerts are false positives, and analysts spend significant time reviewing routine cases.

This project builds an AI assistant that can:

- Analyze suspicious transaction alerts
- Retrieve relevant fraud typologies and compliance guidance
- Score transaction risk
- Draft analyst-style investigation notes
- Escalate high-risk or low-confidence cases to human reviewers
- Evaluate answer quality using LLM-as-judge, DeepEval, and RAGAS

## Core Capabilities

- Multi-agent orchestration using LangGraph
- Intent detection and routing
- RAG over public fraud, cybersecurity, and compliance documents
- Structured transaction analysis
- Re-ranking for better retrieval quality
- Human-in-the-loop approval workflow
- Conversation memory
- JSON structured outputs with Pydantic
- LangSmith tracing
- DeepEval and RAGAS evaluation
- FastAPI backend
- Optional Streamlit analyst UI

## Agents

The system will include:

1. Supervisor Agent
2. Intent Detection Agent
3. Transaction Analyzer Agent
4. Regulation RAG Agent
5. Risk Scorer Agent
6. Investigation Writer Agent
7. Human-in-the-Loop Agent
8. Evaluator Agent

## Planned Tech Stack

- Python 3.11+
- LangGraph
- LangChain
- FastAPI
- Pydantic
- ChromaDB or Qdrant
- Re-ranker model
- LangSmith
- DeepEval
- RAGAS
- pytest
- Streamlit optional

## Folder Structure

```text
agentic-fraud-investigator/
├── app/
│   ├── api/
│   ├── core/
│   ├── config/
│   ├── agents/
│   ├── graph/
│   ├── rag/
│   ├── tools/
│   ├── memory/
│   ├── evaluation/
│   ├── schemas/
│   ├── prompts/
│   ├── services/
│   └── utils/
├── data/
│   ├── raw/
│   ├── processed/
│   ├── documents/
│   └── eval/
├── tests/
├── docs/
├── scripts/
├── notebooks/
├── README.md
└── pyproject.toml

---

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate
python app/main.py

