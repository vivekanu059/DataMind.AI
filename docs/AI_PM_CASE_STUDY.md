# AI Product Management Case Study: DataMind.ai

**Product:** DataMind.ai (`https://data-mind-ai-pi.vercel.app/`)  
**Role:** AI Product Manager & Builder  
**Artifacts:** [Golden Eval Scorecard](../evals/EVAL_SCORECARD.md) · [v1.1 Activation PRD](PRD_V2_ACTIVATION.md) · [Telemetry & Self-Healing Spec](PRODUCT_OPS_TELEMETRY.md)

---

## 1. The Opportunity & User Problem
Non-technical **Operations, Finance, and Sales** teams live in messy spreadsheets (`CSV`, `Excel`, `JSON`, `Parquet`) and wait days for Data Analysts to write SQL and build dashboards. Existing "Chat-with-CSV" wrappers fail in production for three reasons:
1. **Silent Hallucinations:** Single-prompt LLMs invent column names or run unverified calculations.
2. **Brittle Execution:** One syntax or type-cast error breaks the entire user session.
3. **Opaque Cleaning:** Modifying nulls/duplicates without an audit trail destroys trust with Finance/Ops users.

---

## 2. Why Multi-Agent Architecture (Product Trade-Off)
Instead of a single LLM prompt, DataMind.ai decomposes the workflow into four specialized stages (**Profiler → Cleaner → Strategist/SQL → Visualizer**) backed by **DuckDB**:
* **Why DuckDB over Python-in-LLM?** Deterministic, millisecond-level SQL execution (`P95 < 5ms` locally) with strict schema validation—preventing LLM arithmetic hallucinations.
* **Why Self-Healing Retry Loop (Max 2 Retries)?** When DuckDB throws a schema or type-cast error, the agent inspects the error and self-corrects rather than surfacing raw stack traces to non-technical users.

---

## 3. AI Evals & Quality Engineering
To ship reliably, I built a **30-case Golden Eval Suite** ([golden_eval_set.json](../evals/golden_eval_set.json)) executed by [run_eval.py](../evals/run_eval.py):
* **Tier 1 (10 Simple SQL):** Aggregations, top-N, region/payment slices.
* **Tier 2 (12 Complex SQL):** `LAG()` MoM growth, cohort repeat buyers, window rankings, SLA breach rates.
* **Tier 3 (8 Adversarial / Ambiguous):** Missing columns (`profit margin` when only `revenue` exists), ambiguous prompts (`"Why did sales drop?"`), PII requests, and destructive DDL (`DROP TABLE`).

**Verified Eval Gate:** 100% of Golden SQL queries execute cleanly on DuckDB, and schema/safety guardrails catch 100% of adversarial/missing-column prompts before LLM SQL generation.

---

## 4. Model Routing & Unit Economics Trade-Off
Running every agent on a frontier reasoning model makes a free tier (`500 compute credits`) unsustainable and slow (`~7.8s` P95).

```mermaid
flowchart LR
    Q["User Prompt"] --> G["Schema & Safety Guard<br/>(Deterministic < 5ms)"]
    G -->|"Unsafe / Missing Col"| R["Clarify or Refuse<br/>(0 LLM Cost)"]
    G -->|"Valid"| F["Fast Model (Flash)<br/>Profile + Tier-1 SQL"]
    F -->|"DuckDB Success"| V["Render Dashboard"]
    F -->|"SQL Error"| P["Frontier Model (Pro)<br/>Self-Heal Escalation (Max 2)"]
    P --> V
```

* **Trade-Off Decision:** Routing Profiling, Cleaning, and Tier-1 SQL to a fast model and escalating **only** failed queries/complex joins to a frontier model cuts modeled **Cost per 1,000 Dashboards from $24.50 → $8.90 (-63.7%)** and **P95 E2E latency from 7.8s → 3.4s**, while maintaining **94.5% post-heal SQL accuracy**.

---

## 5. Next Iteration (v1.1 Activation & Trust)
Post-launch audit of `data-mind-ai-pi.vercel.app` identified an auth wall before users can test a sample file. [PRD_V2_ACTIVATION.md](PRD_V2_ACTIVATION.md) specifies a **50/50 A/B test** introducing a 1-click `sales_q3.csv` interactive sandbox and a downloadable **Cleaning Audit Log**.
