# Exiqo AI Engineering Ramp-Up

This repository contains module-wise exercises and mini-assignments completed as part of the **Exiqo Ramp-Up Plan (Devs)**. 

---

## Repository Structure

```text
Exiqo-Ramp-Up/
├── module-0
├── module-1/
├── module-2/
├── module-3/
├── module-4/
├── module-5/
└── module-6/
```

---

## Module-Wise Exercises & Assignments

### [Module 0: How LLMs Work](./module-0-how-llms-work)
* **Prerequisites:** Conceptual Python notebook demonstrating token counting/cost estimation, temperature `0` vs `1`, reducing hallucinations via grounding, and semantic ranking of 10 sentences using embeddings.
* **Stack:** Python notebook, tokenizer utility, local Ollama or approved model endpoint, embedding model.

### [Module 1: AI-Assisted Engineering & Harness Building](./module-1-ai-assisted-engineering-and-harness-building)
* **Prerequisites:** Reusable project rules, command templates (`/review`, `/gen-tests`), repeatable quality hooks, and a validated MCP server around a sample/internal API.
* **SDLC:** Expense and approval API built from requirements through authentication, RBAC, audit history, tests, CI, and seeded-bug harness evaluation.
* **PDLC:** Engineering-ready PRD, user journeys (employee, manager, admin), and MoSCoW-prioritized MVP backlog from a vague business brief.
* **Stack:** MCP SDK, Cursor commands & rules, hooks, Node.js/TypeScript, Express/NestJS, PostgreSQL, GitHub Actions, Semgrep.

### [Module 2: LLM Fundamentals, Prompting & Tool Calling](./module-2-llm-fundamentals-prompting-and-tool-calling)
* **Prerequisites:** Reusable LLM provider adapter, versioned prompt-template manager, schema-based output validation, tool registry/executor (with permissions, timeouts, retries), interaction-loop manager, and MCP exposure.
* **SDLC:** **AI Developer Assistant** that reviews code changes using validated tools (`search_code`, `get_file`, `run_tests`) with session handling and failure tests.
* **PDLC:** **Internal Company Policy Assistant** specification defining supported/out-of-scope queries, fallback/escalation rules, and human-reviewed scenarios.
* **Stack:** Python, FastAPI, Ollama / provider SDK, Pydantic, MCP SDK, pytest, structured logging.

### [Module 3: RAG & Knowledge-Based AI Applications](./module-3-rag-and-knowledge-based-ai-applications)
* **Prerequisites:** Document ingestion/parsing pipeline, configurable chunking comparer, embedding & vector-store adapters, retrieval benchmark script, hybrid search + reranking, citation utility, and MCP retrieval server.
* **SDLC:** **Codebase Q&A Assistant** with source citations comparing vector retrieval, keyword search, and agentic grep.
* **PDLC:** **Company Knowledge Assistant** over policies/PRDs enforcing metadata-based access control and safe handling of missing/conflicting info.
* **Stack:** Python, FastAPI, Ollama (`nomic-embed-text`), ChromaDB / Qdrant / PostgreSQL (`pgvector`), LangChain / LlamaIndex, Tree-sitter, BGE reranker, Ragas.

### [Module 4: Agentic Workflows & Orchestration](./module-4-agentic-workflows-and-orchestration)
* **Prerequisites:** Shared workflow state/checkpoint interface, conditional routing, approval/escalation nodes, bounded retries, idempotent execution, OpenTelemetry tracing, and framework comparison (Strands / Bedrock AgentCore vs. LangGraph).
* **SDLC:** **Issue-to-PR Agent** that plans, edits code on a branch, runs tests with a bounded repair loop, and drafts a PR gated by human approval.
* **PDLC:** **Feedback-Triage Agent** that clusters feedback, checks existing tickets via Module 3 RAG, and queues user stories for human approval.
* **Stack:** Python, Strands Agents, Amazon Bedrock AgentCore, LangGraph, MCP SDK, GitPython, Redis / PostgreSQL, OpenTelemetry.

### [Module 5: Evals, Security & Reliability](./module-5-evals-security-and-reliability)
* **Prerequisites:** Versioned eval datasets, CI regression gates, trace masking, spend caps/rate limits, MCP auth protections, and an OWASP LLM & Agentic Top 10 threat model.
* **SDLC:** Evaluation and security test suite for the AI developer assistant (task completion, seeded-bug recall, prompt-injection tests, secret scanning, and path/permission boundary tests).
* **PDLC:** Golden Q&A dataset with human labels, separate retrieval/answer evaluation, LLM-as-judge calibration, and release thresholds.
* **Stack:** Promptfoo, Inspect AI, Ragas, DeepEval, Langfuse, OpenTelemetry, pytest, Semgrep, Gitleaks.

### [Module 6: Capstone & Readiness Gate](./module-6-capstone-and-readiness-gate)
* **Deployment & Infrastructure:** Conceptual deployment diagram and architecture walkthrough covering hosting, runtime, storage, IAM, secrets, networking, scaling, observability, and rollback.
* **All Tracks:** End-to-end AI application combining Modules 1–5 (harness, reusable LLM/RAG/agent utilities, schema validation, human approvals, eval dataset, and tracing).

## Getting Started

```bash
git clone https://github.com/atharvcd-rsystems/Exiqo-Ramp-Up.git
cd Exiqo-Ramp-Up
```
Follow the `README.md` inside each module folder for specific setup steps, dependencies, and validation commands.
