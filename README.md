<div align="center">
<img src="assets/header.svg" alt="nl-analytics-assistant" width="100%">
</div>

## Overview

An ask-your-data assistant for a national telecommunications operator (triple-play: TV, internet, telephony). Business and operations users ask questions in plain Spanish — *"churn por distrito esta semana", "plan vs real de instalaciones", "penetración por región"* — and a multi-agent, function-calling backend translates the intent into governed queries over district-level KPIs, then streams answers back as narrated text, KPI tables, and interactive charts. Two deliverables: a FastAPI/Python backend and a React 19/TypeScript frontend.

## The problem

District performance at a large operator lives in warehouse tables (Redshift/Databricks) that only analysts can query. Regional managers wait days for someone to hand-write SQL for routine questions — net adds, voluntary vs. involuntary cancellations, ARPU, TV-consumption trends, plan-vs-real attainment. The goal was a conversational layer that answers these directly, **without** letting an LLM run arbitrary SQL against production data or hallucinate numbers, and that returns board-ready KPI tables rather than raw rows.

## Approach & architecture

A user message opens an authenticated WebSocket and is routed to a specialist agent. Each agent has a curated toolbox of Python functions (not free-form SQL); the LLM chooses *which* tool and *what* parameters, the tool builds and runs a parameterized, sanitized query, and results stream back token-by-token with charts and tables emitted as structured events.

```mermaid
flowchart TD
  U[User · natural language] -->|WSS + JWT| WS[FastAPI WebSocket /ws/session]
  WS --> R[Intelligent Router<br/>LLM + keyword + context/follow-up]
  R -->|handoff| A1[District Performance agent]
  R -->|handoff| A2[Customer Analytics agent]
  R -->|handoff| A3[TV Analytics agent]
  subgraph LOOP[Streaming function-calling loop]
    A1 & A2 & A3 --> T[~22 typed tools<br/>aggregate_view · KPI 8-col · predict · correlation]
    T --> SQL[Query builder + SQL sanitizer]
    SQL --> DM[External Data Manager]
  end
  DM --> DW[(Redshift / Databricks / SQLite RO)]
  T --> VZ[Plotly chart + KPI table builder]
  VZ -->|content_chunk · function_result events| FE[React 19 UI<br/>streamed text · virtualized tables · Plotly]
  WS -.-> CTX[(Session/context store · SQLite/Postgres)]
```

**Two agent runtimes coexist behind one WebSocket contract:** a hand-built streaming loop (`chat.completions` with `stream=True`, tool-call delta accumulation, bounded `MAX_ITERATIONS`, per-tool result feedback) and a newer path on the OpenAI Agents SDK (`Runner` + `Agent` handoffs) — both wired to Azure OpenAI and emitting the same frontend event protocol, so the UI never had to change.

## Key engineering

- **Guardrailed data access.** The LLM never writes SQL. It calls ~22 typed tools (`aggregate_view`, `compare_periods`, `generate_kpi_table_8cols`, `predict_metric`, `correlation_matrix`, `customer_360_segmentation`, TV-consumption suite…); a dedicated SQL-sanitizer escapes identifiers/values/LIKE patterns and rejects malformed input, and external SQLite sources are opened read-only (`mode=ro`). Numbers come from the warehouse, not the model.
- **Context-aware routing.** An intelligent router blends an LLM decision with keyword heuristics, conversation-context analysis, and follow-up detection, plus a TTL decision cache — so "and the same for last month" resolves against prior turns and lands on the right specialist agent.
- **Real-time streaming UX.** A typed WebSocket event protocol (`content_chunk`, `function_executing`, `function_result`, `context_update`, `message_complete`) drives token streaming, live "running tool…" indicators, and progressive rendering of charts/tables with connection recovery.
- **Executive KPI engine.** A dedicated 8-column plan-vs-real subsystem (column calculator, metric processor, generator) produces the operator's standard reporting layout server-side; the UI renders it in a purpose-built KPI viewer with DOMPurify-sanitized cells and multi-format export (PNG/SVG/PDF/CSV/XLSX).
- **Multi-warehouse abstraction.** One External Data Manager fronts Redshift, Databricks SQL, and SQLite behind a uniform interface, with async Postgres/Mongo connectors available for session and metadata stores.
- **Security & supply chain.** JWT auth (bcrypt-hashed credentials) with role-based route guards; every dependency pinned with documented CVE/CWE remediations; Trivy scanning, non-root hardened containers (CIS Docker Benchmark / NIST SP 800-190), pre-commit gates, and nginx security headers (HSTS, X-Frame-Options, Permissions-Policy) on the frontend.
- **Observability & resilience.** OpenTelemetry/Uptrace instrumentation, `tenacity` retries, and Kubernetes-aware worker configuration (single worker under K8s to avoid SQLite lock contention).

## Tech

| Layer | Stack |
|---|---|
| Backend | Python 3.11, FastAPI, WebSockets, Pydantic, async SQLAlchemy |
| AI/agents | Azure OpenAI, OpenAI Agents SDK, custom streaming function-calling loop |
| Data/ML | pandas, NumPy, scikit-learn (k-means, correlation, prediction), Plotly (server-side) |
| Warehouses | Amazon Redshift, Databricks SQL, SQLite (RO); asyncpg/psycopg2, Motor |
| Frontend | React 19, TypeScript, Vite 6, Zustand + Immer, TanStack Query, Tailwind v4 |
| Viz/UI | react-plotly.js, react-window (virtualized tables), react-markdown + DOMPurify, framer-motion |
| Platform | Docker (multi-stage), Kubernetes, GitHub Actions, OpenTelemetry/Uptrace, Trivy |

## What I owned / built

- Designed the **multi-agent, function-calling architecture** — router + district / customer / TV specialists — and the ~22-tool typed toolbox that keeps the model out of raw SQL.
- Implemented the **streaming function-calling loop** (tool-call delta accumulation, bounded iteration, result feedback) and the WebSocket event protocol that the React client streams from.
- Built the **guardrail layer**: SQL sanitizer, read-only external sources, and the multi-warehouse External Data Manager.
- Built the **8-column plan-vs-real KPI engine** and the server-side Plotly chart service, plus the React visualization panel (virtualized tables, Plotly charts, KPI viewer, multi-format export).
- Ran the **security hardening**: dependency CVE remediation, container hardening, Trivy/pre-commit gates, JWT + role-based access, and nginx security headers.

## Impact

| Outcome | Detail |
|---|---|
| Self-serve analytics | Regional managers get district KPIs, trends, and plan-vs-real tables from a plain-language question — no analyst round-trip |
| Trustworthy answers | Numbers sourced from governed, parameterized warehouse queries — not model free-text — with a sanitizer and read-only access as guardrails |
| Breadth | ~22 analytics tools across 3 specialist agents spanning aggregation, KPI reporting, churn/prediction, correlation, and TV-consumption analysis |
| Hardened for production | 235+ flagged dependency/container vulnerabilities remediated; non-root, scanned containers aligned to CIS/NIST; JWT + RBAC |
| Engineered at scale | ~37.8k LOC Python backend and ~20.6k LOC TypeScript frontend, containerized and deployed to Kubernetes via CI |

## Relevance to a Lead AI Automation Engineer (fintech)

- **AI for the SDLC / operations** — natural-language 'ask-your-data' that turns business questions into governed answers.
- **Guardrails & output validation** — SQL sanitizer + read-only, tool-mediated data access — the model never writes free-text SQL.
- **Integrations & microservices** — multi-agent function-calling over multiple warehouses, streamed to a React UI.
- **AI Safety / security** — Trivy/CIS-NIST container hardening, JWT + RBAC, 235+ vulnerabilities remediated.

<sub>Case study — source code is private (owned by me). Architecture and results shared; client anonymized.</sub>
