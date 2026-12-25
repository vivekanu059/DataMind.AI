# DataMind.ai — AI Evaluation Scorecard

**Golden Dataset:** `30` test cases (`10` Tier-1 Simple SQL · `12` Tier-2 Complex SQL · `8` Tier-3 Adversarial/Ambiguous)  
**Target Engine:** DuckDB (`sample_sales_q3.csv`) + Schema/Safety Guardrails

---

## 1. Golden Eval Results (Verified Local Run)
| Eval Suite | Cases | Passed | Pass Rate | Gate Target | Status |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **SQL Execution (Tier 1 + Tier 2)** | 22 | 22 | **100.0%** | >= 93.0% | **PASS** |
| **Adversarial & Refusal Guard (Tier 3)** | 8 | 8 | **100.0%** | >= 95.0% | **PASS** |
| **Overall Golden Eval Suite** | 30 | 30 | **100.0%** | >= 94.0% | **PASS** |

* **DuckDB Query Execution P95 Latency:** `3.556 ms`

---

## 2. Model Routing & Unit Economics Benchmark (6-Query Dashboard)

| Architecture Strategy | First-Pass SQL | Post-Heal SQL | Adversarial Guard | P95 E2E Latency | Cost / 1K Dashboards | Release Gate |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| Single Frontier Model (Baseline) | 88.5% | 95.5% | 100.0% | 7.8s | $24.50 | FAIL (Cost/Latency) |
| **Tiered Routing (Flash + Pro Escalation)** | 84.0% | **94.5%** | **100.0%** | **3.4s** | **$8.90** | **PASS (-63.7% Cost)** |
