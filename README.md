# Manoj Padala
**Forward deployed AI engineer · Mechanical engineer · Austin, TX**

I take AI from a client's problem to production: discovery, architecture, code,
infrastructure, and iterating with the people who use it.

## Problems I've solved
Most of this is private client work at Adeptia (a B2B data-integration platform
used by Fortune 500 companies), through Nymbl. Happy to walk through any of it.

**An enterprise platform with no AI → agents that can safely operate it**  
Started and architected an MCP gateway: 145+ legacy REST APIs turned into ~150 typed
tools (CRUD, AI mapping, monitoring) for Claude, Cursor and in-house agents.
OAuth 2.1 with PKCE (built in 6 days for GA), per-request tenant isolation,
stateless replicas on Kubernetes, and write tools that read back every change.

**Failure triage across 5 to 6 screens → one plain-English question**  
Observe asks across integration executions, AI traces, infrastructure logs and
metrics, and dependency health, then returns a live dashboard with the likely cause
and fix, grounded in the knowledge base. It grew into the observability layer for
every AI service: usage, health and Slack alerts.

**AI with no context → grounded, multi-tenant retrieval**  
A RAG knowledge base over product docs and support tickets: hybrid search with
reranking, Recall@5 0.90, 290 ms p95, each customer's data isolated. Knowledge Gate
in front of it blocks corrupt or duplicate data with an LLM judge that fails closed.

**AI that demoed well but dropped data → measured and deterministic-first**  
Moved data mapping from a LangGraph multi-agent pipeline to a deterministic engine,
with the LLM handling only what's left (F1 0.851 on 1,000 fields). The evaluation loop
(OpenTelemetry + Langfuse) scores every user accept, reject or edit.

**Every service calling LLMs its own way → one shared client**  
4 providers, circuit breakers, fallback chains and per-call cost, so per-customer
AI cost went from $0 to real.

**Clients locked into low-code licenses → software they own**  
Agents that analyze low-code exports and rebuild them as full-stack apps,
spec-driven so every migration is repeatable.

## Before software
Head of Design, Shell Eco-Marathon team: CFD/FEA, carbon-fibre build,
1st place India 2018. Also 2nd place at a Meta-sponsored hackathon.

## Stack
TypeScript · Python · MCP · LangGraph · RAG (pgvector) · Langfuse · OpenTelemetry ·
Kubernetes / Helm · Azure · AWS

[LinkedIn](https://www.linkedin.com/in/manoj-487506178/) · manojpadala789@gmail.com
