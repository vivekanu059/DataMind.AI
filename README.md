# DataMind.ai — Autonomous Multi-Agent BI Platform

> **Live App:** [data-mind-ai-pi.vercel.app](https://data-mind-ai-pi.vercel.app/)  
> **AI PM & Ops Docs:** [AI PM Case Study](docs/AI_PM_CASE_STUDY.md) · [Golden Eval Scorecard](evals/EVAL_SCORECARD.md) · [1-Page PRD (v1.1)](docs/PRD_V2_ACTIVATION.md) · [Product Ops Telemetry](docs/PRODUCT_OPS_TELEMETRY.md)

Upload a spreadsheet (`CSV`, `Excel`, `JSON`, `Parquet`), ask a question in plain English, and get an interactive dashboard. Specialist AI agents profile the dataset, clean anomalies, write and self-heal DuckDB SQL queries, and assemble global + per-chart filtered visualizations.

---

## Agentic Architecture & Self-Healing Loop

```mermaid
flowchart LR
    U["User Uploads CSV &<br/>Asks Question"] --> P["1. Profiler Agent<br/>Schema, Types & Outliers"]
    P --> C["2. Cleaner Agent<br/>Nulls, Duplicates & Formats"]
    C --> S["3. Strategist & SQL Agent<br/>LangGraph + DuckDB"]
    S -->|"SQL Error"| R["Self-Healing Retry Loop<br/>(Max 2 Attempts)"]
    R --> S
    S -->|"Valid Result"| V["4. Visualizer<br/>KPIs + Global & Per-Chart Filters"]
```

---

## Why This Matters (Product & Product Ops Highlights)
* **Target Personas:** Built for **Operations, Finance, Sales, and Researchers** who live in spreadsheets but lack SQL/BI bandwidth.
* **Self-Healing Query Ops:** Categorizes DuckDB execution failures (`schema_mismatch`, `type_cast_error`, `ambiguous_prompt`) and recovers automatically without double-charging user compute credits.
* **Two-Level Interactive Filtering:** Supports both dataset-wide global filters (derived from CSV columns) and per-chart drilldowns.
* **v1.1 Product Roadmap:** Defined in [docs/PRD_V2_ACTIVATION.md](docs/PRD_V2_ACTIVATION.md) to replace the pre-auth wall with a 1-click `sales_q3.csv` interactive sandbox and a transparent Cleaning Audit Log.

---

## Tech Stack
* **AI & Orchestration:** LangGraph (ReAct Agents), Structured Outputs, Multi-Model LLM Routing
* **Data Engine:** DuckDB (in-memory analytical SQL), PostgreSQL
* **Frontend:** React, TypeScript, Tailwind CSS
