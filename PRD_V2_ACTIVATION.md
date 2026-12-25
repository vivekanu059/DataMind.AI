# 1-Page PRD: DataMind.ai — Zero-Friction Sandbox & Cleaning Audit Trail (v1.1)

**Author:** Vivek Anurag  
**Status:** Proposed v1.1 Iteration (Post-Launch Audit of `data-mind-ai-pi.vercel.app`)  
**Target Personas:** Operations Analysts, Finance Teams, Sales Ops, Students/Researchers

---

## 1. Problem Statement
DataMind.ai currently requires account creation (`500 compute credits`) **before** a visitor can upload a file or interact with a live dashboard. Additionally, while the landing page highlights automatic cleaning (`"fixed 214 null values, removed 31 duplicates"`), users have no transparent audit log of *which* rows were modified.  
**Result:** High Day-1 sign-up bounce rate and hesitation from Finance/Ops users who need data auditability before trusting AI-generated KPIs.

---

## 2. Goals & Success Metrics
* **North Star Metric:** **Time-to-First-Dashboard (`TTFD`)** and **% of New Visitors Rendering ≥ 1 Filtered Chart**.
* **Primary Goals (v1.1):**
  1. Let visitors experience the **Profile → Clean → Analyze → Visualize** loop in **< 20 seconds** without creating an account.
  2. Surface a transparent **Cleaning Diff / Audit Log** for every dataset so users trust the output.
* **Guardrail Metrics:**
  * Abuse/compute cost per anonymous session stays `< $0.02` (via pre-cached sample datasets + rate-limited custom uploads).
  * `First-Pass + Self-Healed SQL Success Rate >= 94%`.

---

## 3. Proposed Scope (v1.1)

### Must-Have (In Scope)
1. **1-Click Interactive Sandbox (`Try with sales_q3.csv`):**
   * Add a secondary CTA on the Hero (`Try live sample — no sign-up`) that opens the real workspace pre-loaded with `sales_q3.csv` (or `ops_fulfillment.csv`).
   * Allow users to run up to **3 pre-indexed or live prompts** and test **global + per-chart filters** before prompting for sign-up to upload their own files.
2. **Transparent Cleaning Audit Drawer:**
   * Replace the static log text with an expandable **Data Health & Cleaning Log** showing: column-level null fills, duplicate rows dropped, and a toggle to download the cleaned CSV.
3. **Trust & Legal Footer:**
   * Add an AI accuracy disclaimer, clear compute-credit pricing/burn rules, and direct links to GitHub/Docs.

### Explicit Non-Goals (Out of Scope for v1.1)
* **Live Database Connectors (Postgres/Snowflake):** Keep v1.1 focused on flat-file workflows (`CSV`, `Excel`, `JSON`, `Parquet`) to avoid auth/VPC complexity.
* **Multi-User Team Collaboration / RBAC:** Defer shared workspaces until single-player activation > 35%.

---

## 4. Experimentation (A/B Test Plan)
* **Hypothesis:** Allowing visitors to interact with a pre-loaded `sales_q3.csv` dashboard before hitting the sign-up modal will increase **Workspace Activation Rate** by **+25%** without hurting sign-up quality.
* **Split:** 50% Control (current Auth-First modal) vs. 50% Variant (`Try live sample` sandbox → soft sign-up gate on custom file upload).
* **Primary Metric:** `% of landing visitors who run ≥ 1 query and apply ≥ 1 filter`.
* **Counter Metric:** Paid/free compute cost per activated user & sign-up completion rate.
