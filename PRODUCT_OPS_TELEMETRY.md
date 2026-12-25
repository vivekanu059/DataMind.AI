# DataMind.ai — Product Operations & Telemetry Specification

**Product:** DataMind.ai (`https://data-mind-ai-pi.vercel.app/`)  
**Owner:** Product Operations  
**Core Stack:** LangGraph (ReAct Agents), DuckDB, PostgreSQL, React / TypeScript

---

## 1. Purpose
DataMind.ai automates the workflow from raw spreadsheet (`CSV`, `Excel`, `JSON`, `Parquet`) to an interactive dashboard using 4 stages: **Profile → Clean → Analyze (Self-Healing SQL) → Visualize**.  
Without Product Ops instrumentation, three risks break user trust and unit economics:
1. **Silent Activation Drop-Off:** Users hit the auth wall (`500 compute credits` sign-up) or upload a messy file and churn before rendering their first dashboard.
2. **Unbounded Credit Burn:** ReAct SQL-retry loops can silently consume LLM tokens and user compute credits on unrecoverable queries.
3. **Opaque Data Cleaning:** Automatic null/duplicate removal without an audit trail causes Finance/Operations users to distrust the numbers.

---

## 2. Activation & Retention Funnel Instrumentation

| Event Name | Trigger | Key Properties | Funnel Stage |
| :--- | :--- | :--- | :--- |
| `auth_modal_opened` | Click `Start analyzing free` | `source_cta`, `device` | Acquisition |
| `signup_completed` | Account created (`500` credits granted) | `auth_method` (`email` / `google`) | Activation |
| `file_uploaded` | Spreadsheet uploaded to workspace | `file_ext`, `row_count`, `col_count`, `size_kb` | Activation |
| `profile_clean_completed` | Profiler & Cleaner finish | `nulls_fixed`, `dupes_removed`, `duration_ms` | Core Value |
| `query_submitted` | User submits natural-language question | `prompt_length`, `dataset_id` | Core Value |
| `sql_execution_failed` | DuckDB rejects generated SQL | `error_type`, `retry_attempt` (`1..3`) | Reliability Ops |
| `self_heal_recovered` | Retry succeeds after `sql_execution_failed` | `attempts_needed`, `recovery_ms` | Reliability Ops |
| `dashboard_rendered` | Charts & KPIs render on screen | `chart_count`, `time_to_first_chart_sec`, `credits_used` | **North Star Event** |
| `filter_applied` | User toggles global or per-chart filter | `filter_level` (`global` / `chart`) | Engagement |

---

## 3. SQL Failure Taxonomy & Self-Healing Ops

```mermaid
flowchart LR
    A["SQL-Engineer Agent<br/>Generates DuckDB Query"] --> B{"DuckDB Execution"}
    B -->|"Success"| C["Render Chart & Log<br/>First-Pass Success"]
    B -->|"Error"| D["Classify Failure Mode"]
    D -->|"Schema / Column Mismatch"| E["Inject Profiler Schema<br/>& Retry (Max 2)"]
    D -->|"Type Cast / Date Format"| F["Apply DuckDB TRY_CAST<br/>& Retry (Max 2)"]
    D -->|"Ambiguous Prompt"| G["Stop Retry & Ask User<br/>Clarifying Question"]
    E --> H{"Recovered?"}
    F --> H
    H -->|"Yes"| I["Log self_heal_recovered<br/>(0 Extra Credit Charge)"]
    H -->|"No"| J["Graceful Fallback +<br/>Log P1 Failure Ticket"]
```

### Operational Guardrails (Credit & Latency Governance)
* **No Double-Billing on Retries:** Users are only charged compute credits for **1 successful query execution**, never for internal ReAct self-healing retries.
* **Hard Retry Cap:** Maximum **2 self-healing attempts** per user prompt (`< 8s` timeout) to prevent runaway LLM latency.
* **Weekly Ops Review Metric:** Track `First-Pass SQL Success Rate` (target `>= 82%`) and `Post-Heal Recovery Rate` (target `>= 94%`). Any cluster of `schema_mismatch` errors triggers a Profiler prompt update.

---

## 4. Data Cleaning Auditability & Trust SOP
Because target personas (**Operations, Finance, Sales**) make business decisions from these dashboards:
1. Every cleaning action (`nulls_fixed`, `dupes_removed`, `type_coercions`) must be surfaced in a downloadable **Cleaning Audit Log** alongside the dashboard.
2. Add a persistent **AI Verification Disclaimer** on generated reports reminding users to spot-check financial totals against source files.
