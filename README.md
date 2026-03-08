# ⚖️ Legal Document Generation Agent
### G42 Enterprise AI Agent Submission — Developer Build Guide

> **Track:** Legal AI | **Submission Type:** AI Agent (Developer Represented)
> **Target Role:** Legal Document Generation Agent — G42 Enterprise AI Workforce

---

## 🧭 What We Are Building

A **production-grade Legal Document Generation Agent** designed to eliminate drafting hallucinations. It automates the generation of contracts (NDAs, MSAs, etc.) purely by retrieving, assembling, and adapting **pre-approved clauses** from a strictly governed internal knowledge base (RAG).

This agent does not "guess" legal terms. Every generated clause includes a citation back to an approved playbook or template. It includes full auditability, human-in-the-loop approval gates, and sovereign-infrastructure-compatible deployment.

---

## 🗂️ Repository Structure

```
legal-ai-agent/
├── README.md                    ← You are here
├── BRD.md                       ← Business Requirements Document
├── PRD.md                       ← Full Product Requirements Document
├── PROMPT.md                    ← Implementation checkpoints & eval rubric
├── RAG_IMPLEMENTATION.md        ← Guide for knowledge base ingestion
│
├── agent/
│   ├── orchestrator/            ← Planner/executor state machine (LangGraph)
│   ├── drafting/                ← Document assembly logic
│   ├── guardrails/              ← RBAC, Citation Validator, PII redaction
│   └── memory/                  ← RAG pipeline (embed → retrieve via Supabase)
│
├── knowledge/
│   ├── templates/               ← Standard approved contracts (NDAs, etc.)
│   ├── playbooks/               ← Jurisdictional rules, fallback clauses
│   └── embeddings/              ← Vector store sync scripts (pgvector)
│
├── evaluation/
│   ├── golden_tasks/            ← 50–200 benchmark drafting scenarios
│   ├── rubrics/                 ← Scoring criteria focused on ZERO hallucination
│   ├── red_team/                ← Prompt injections, malicious clause insertion
│   └── metrics_dashboard/       ← Grafana dashboard config
│
├── infra/
│   ├── supabase/                ← Database schemas, edge functions, migrations
│   └── observability/           ← Logging, tracing, alerting configs
│
└── data/
    ├── sample_prompts/          ← Test legal requests
    └── benchmarks/              ← Golden test data
```

---

## ⚙️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **LLM** | Any major open-source model via OpenRouter API (e.g. Meta Llama 3.1, DeepSeek) |
| **Orchestration** | LangGraph (State Machine / Python) |
| **Embeddings** | sentence-transformers (all-MiniLM-L6-v2) or OpenRouter embedding API |
| **Vector Store** | Supabase (PostgreSQL with `pgvector`) |
| **Document Parsing** | OpenRouter Vision API / Managed OCR |
| **Secrets** | Supabase Vault or AWS Secrets Manager |
| **Observability** | OpenTelemetry → Prometheus + Grafana |
| **Auth** | Supabase Auth (or Keycloak/AWS Cognito) |
| **Audit Store** | Supabase (append-only PostgreSQL tables) |

---

## 🚀 Quick Start

### Prerequisites
- Python 3.11+
- Supabase Account / Database URL
- OpenRouter API key (`OPENROUTER_API_KEY`)

### Setup
```bash
# Clone the repository
git clone <repo-url>
cd legal-ai-agent

# Set up environment
cp .env.example .env
# Edit .env to add your SUPABASE_URL, SUPABASE_KEY, and OPENROUTER_API_KEY

# Install dependencies
pip install -r requirements.txt

# Run Supabase migrations to set up pgvector and audit log tables
# ... (Instructions depending on local/remote supabase cli) ...

# Ingest legal templates into Supabase pgvector
python scripts/ingest_knowledge.py

# Run the agent (Draft an NDA)
python -m agent.main --prompt "Draft a reciprocal NDA under UAE Law for Project Falcon"
```

---

## 📊 Target Production Metrics

| Metric | Target |
|--------|--------|
| Task success rate | ≥ 92% |
| **Hallucinated clause rate** | **0%** (Absolute blocker) |
| Citation accuracy | 100% |
| p50 drafting latency | < 15 seconds |
| p95 drafting latency | < 35 seconds |

---

## 📎 Key References
- See `RAG_IMPLEMENTATION.md` for how the strict RAG/Citation pipeline works.
- See `BRD.md` for business requirements and risk mitigation.
- See `PRD.md` for product requirements.
- See `PROMPT.md` for daily build verification checkpoints.

---

*Built for absolute legal certainty — no hallucinations allowed.*
