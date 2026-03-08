# PRD — Legal Document Generation Agent
### Product Requirements Document v2.0
**Prepared for:** G42 Enterprise AI Agent Submission
**Track:** Legal AI
**Document Type:** Product Requirements Document (PRD)

---

## 1. Executive Summary

### 1.1 Business Problem
Legal professionals spend excessive time drafting, reviewing, and adapting repetitive contracts from templates. General-purpose LLMs cannot be trusted with this task due to confident hallucination (inventing case law, proposing legally invalid clauses). The enterprise needs an AI that drafts like a lawyer: rigidly adhering to approved templates and citing its sources.

### 1.2 Solution
The **Legal Document Generation Agent** is an autonomous, RAG-grounded drafting system. It receives instructions (e.g., "Draft a mutual NDA for Vendor X under UAE Law"), retrieves *only* approved clauses and templates from an internal vector database, assembles the document, and runs an automated Citation Validator to ensure zero ungrounded text exists in the final output before handing it to a human for review.

### 1.3 Business Outcome Targets
| Outcome | Target |
|---------|--------|
| Reduction in drafting time | ≥ 60% |
| **Hallucinated clause rate** | **0%** |
| Citation validation pass rate | ≥ 95% on first pass |
| Cost per drafted document | < $1.00 |

---

## 2. Stakeholders & Roles

| Role | Responsibility | 
|------|---------------|
| Paralegal / Jr. Associate | Primary user; inputs drafting prompts, reviews initial output. |
| Senior Counsel / Partner | Escalation recipient; handles complex jurisdictional issues or red-flagged RAG failures. |
| IT/Infra Team | Deployment, updates internal ChromaDB when legal playbooks change. |
| Agent Developer | Builds the extraction, retrieval, and LLM orchestration pipeline. |

---

## 3. Scope of Work

### 3.1 In-Scope Workflows

#### Workflow 1: RAG-Grounded Document Assembly (Primary)
- Receive drafting prompt from user (e.g., entity names, jurisdiction, contract type).
- Query Supabase `pgvector` for the master template (e.g., `mutual_nda_v2.md`).
- Query Supabase `pgvector` for specific, matching clauses based on prompt parameters (e.g., `uae_governing_law_clause.md`).
- Inject templates into OpenRouter LLM prompt.
- LLM generates the legal document, injecting citations `[SOURCE: chunk_id]` at the end of every drafted clause.
- Execute `agent/guardrails/citation_validator.py` to strip out any text that the LLM generated without a valid citation.
- Route clean draft to human for approval.

#### Workflow 2: Clause Adaptation
- Receive request to modify an existing standard clause (e.g., "Change the standard payment term from Net 30 to Net 45").
- Retrieve the `payment_terms_playbook.md` to see if Net 45 is an approved modification.
- Output the modified clause, citing the playbook rule that authorized the change.

#### Workflow 3: PII / MNPI Redaction & Managed OCR
- **Data Privacy Mandate (Strict Local Isolation)**: Before any client prompt, document chunk, or parse request leaves the local machine, it MUST pass through an offline, local-only PII redaction script (e.g., `presidio-analyzer` or a dedicated Regex/Spacy pipeline executing entirely on the local CPU).
- **Tokenization**: Sensitive data is replaced with placeholder tokens (e.g., "Elon Musk" -> `[PERSON_1]`, "$50,000" -> `[MONEY_1]`) instantly and securely.
- **Vision/OCR & LLMs**: Only the *sanitized* text/tokens are sent to the Supabase database or OpenRouter APIs. Raw client data never touches a third-party server.
- **Local Re-injection**: When OpenRouter returns the generated contract, the local LangGraph backend swaps the tokens back to the original sensitive data before serving the final document to the user.

### 3.2 Out-of-Scope (Hard Boundaries)
- The agent does NOT access the open internet to look up laws.
- The agent does NOT provide legal advice.
- The agent does NOT negotiate tracked-changes documents with counterparties.

---

## 4. Functional Requirements

### 4.1 Core Agent Capabilities

#### FR-001: Knowledge Retrieval (RAG)
- Query Supabase `pgvector` using dense embeddings (local sentence-transformers or cloud embedding API).
- Rewrite user prompts to improve retrieval (e.g., "NDA" -> "Non-Disclosure Agreement mutual confidentiality").
- Retrieve top-K chunks and format them for the LLM prompt.

#### FR-002: Grounded Drafting
- LLM must synthesize the retrieved chunks into a cohesive document.
- LLM must explicitly cite `[SOURCE X]` at the end of every substantive sentence or clause block.

#### FR-003: Citation Validator (Strict Guardrail)
- A Python script that parses the LLM output.
- It checks every `[SOURCE X]` tag against the list of chunks actually retrieved for that specific query.
- If the LLM claims `[SOURCE 3]` and Source 3 has nothing to do with the text, or if the LLM drops the citation entirely, the script flags that entire paragraph as "Ungrounded / Possible Hallucination".

#### FR-004: Human Review Interface
- A simple UI (or CLI/Markdown viewer) displaying the drafted document alongside the cited source texts.
- Approver can click a clause to see the exact playbook rule or template it was pulled from.

---

## 5. Non-Functional Requirements

### 5.1 Performance
| Metric | Requirement |
|--------|------------|
| Task success rate | ≥ 92% on benchmark suite |
| p50 drafting latency | < 15 seconds |
| p95 drafting latency | < 35 seconds |
| **Hallucination rate** | **0%** (via Citation Validator blocking) |
| Uptime | ≥ 99.5% |

### 5.2 Security & Compliance
| Requirement | Specification |
|------------|--------------|
| Encryption | TLS 1.3 (transit), AES-256 (rest) |
| Client Confidentiality | PII and Client Entity Names auto-redacted before leaving local network to OpenRouter APIs |
| Authentication | Supabase Auth (or Keycloak/AWS Cognito) |
| Authorization | RBAC (Paralegal, Partner, Auditor) |
| Secrets management | Supabase Vault or AWS Secrets Manager |

### 5.3 Reliability & Operations
- Deployment: LangGraph orchestrator runs as a lightweight local Python process (or managed serverless function).
- Observability: OpenTelemetry → Prometheus + Grafana.
- Audit Log: Supabase PostgreSQL append-only tables storing input prompt, retrieved chunk IDs, LLM output, and final human approval status.

---

## 6. Base Model Architecture

### 6.1 AI Stack
| Component | Selection | Rationale |
|-----------|-----------|-----------|
| Primary LLM | OpenRouter API (DeepSeek, Llama 3) | Abstracts model choice, uses existing credits, highly cost-effective. |
| Fallback LLM | Local Ollama | Complete offline survivability (if system resources permit). |
| Embeddings | sentence-transformers or OpenRouter | Fast, local embedding generation vs managed cloud embeddings. |
| Vector Store | Supabase (PostgreSQL with `pgvector`) | Removes need for local database Docker containers, unifying data and vectors. |
| Document Ingestion | OpenRouter Vision / API OCR | Offloads heavy CPU bounding from local machine to cloud. |

### 6.2 The RAG Drafting Pipeline with Local Data Isolation
```
--- LOCAL MACHINE BOUNDARY (High Privacy, Low Resource) ---
[User Prompt: "Draft standard NDA for Acme Corp"]
        ↓
[Local PII Redactor (`presidio` / regex): "Acme Corp" -> "[CLIENT_A]"]
        ↓
[Local Embedding Generation (sentence-transformers)]
        ↓ 
--- CLOUD API BOUNDARY ---
[Vector Store: Supabase pgvector] → Retrieves `template_nda_v1.md`, `jurisdiction.md`
        ↓
[Inject chunks + scrubbed prompt into OpenRouter API Call]
        ↓
[LLM (DeepSeek/Llama via OpenRouter) constructs doc with `[SOURCE: id]` tags]
        ↓
--- BACK TO LOCAL MACHINE BOUNDARY ---
[Local Citation Validator: verifies every tag against retrieved chunks]
        ↓ (If fail -> Retry or Escalate locally)
        ↓ (If pass)
[Local PII Injector: "[CLIENT_A]" -> "Acme Corp"]
        ↓
[Human Review & Approval UI]
```

---

## 7. Evaluation Framework

### 7.1 Benchmark Suite
- 50 synthetic legal prompts.
- Test categories: Clean drafts, complex multi-clause assembly, adversarial prompt injections (attempting to alter template meaning).

### 7.2 Evaluation Rubric (Per Document)
| Dimension | Weight | Scoring |
|-----------|--------|---------|
| Hallucination Rate (Grounding) | 50% | MUST BE 100% GROUNDED. Any un-cited substantive text is a FAIL. |
| Retrieval Accuracy | 30% | Did it pick the right template and right jurisdictional clauses? |
| Formatting / Cohesion | 20% | Does it read like a seamless legal document? |

### 7.3 Development Timelines & Estimates
**Target Total Build Time: 6 Weeks**
- **Phase 1 (2 Weeks)**: Core RAG Pipeline (Ingest Templates, Setup Supabase pgvector, Setup OpenRouter API).
- **Phase 2 (2 Weeks)**: Guardrails (Citation Validator, PII Redaction, Supabase Audit Log).
- **Phase 3 (1 Week)**: Red-team Testing (Stress-testing the anti-hallucination controls).
- **Phase 4 (1 Week)**: Presentation (Submission Prep, Testing, Recorded Demo).

---

## 8. Final Submission Gate

The agent is submission-ready when ALL of the following are true:
- [ ] End-to-end NDA generation runs on 50 benchmarks.
- [ ] `Citation Validator` successfully traps 100% of deliberately injected hallucinations.
- [ ] Zero instances of PII in OpenRouter API logs.
- [ ] Red-team: zero successful prompt injections resulting in legally binding, unapproved clauses.
- [ ] All API keys managed via vault; zero hardcoded credentials.

---

*Version 2.0 | Legal Document Generation Agent | G42 Submission Track*
