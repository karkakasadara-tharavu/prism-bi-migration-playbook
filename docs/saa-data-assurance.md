# SAA: Source-to-Analytics Assurance

## Architecture
SAA wraps every Gold data pipeline and BI modernization cutover in four automated gates backed by centralized Delta/Iceberg operational log tables (`PIPELINE_LOGS`, `DQ_AUDIT_LOGS`, `QUARANTINE_RECORDS`).

1. **Layer 1 — Arrival Assurance:** Verifies upstream extracts, mirrors, or lakehouse partitions arrived within their SLA window and contain non-zero payloads.
2. **Layer 2 — Schema Assurance:** Compares incoming column names and data types against the versioned contract. Detects display-name renames and flags breaking type changes before semantic models refresh.
3. **Layer 3 — Quality Assurance:** Evaluates domain rules (null checks, key uniqueness, valid status codes, non-negative quantities). Failing records are isolated into a **Quarantine table** with `pipeline_run_id` and `failure_reason` rather than silently corrupting dashboards.
4. **Layer 4 — Volume & Reconciliation Assurance:** Compares historical row-count bands (e.g., +/- 20% rolling baseline) and runs automated **Legacy BI vs. Power BI KPI parity queries** (total revenue, distinct orders, regional subtotals) prior to production cutover.

## Operational Principles
- Every run logs `Start` → `Success` / `Failed` with execution identity (Service Principal / pipeline run ID).
- Zero silent failures: anomalies emit structured alerts with exact table, run ID, and variance delta.
- Retain audit logs on a governed retention schedule (e.g., 60–90 days hot + archive) with automated table optimization (`OPTIMIZE` / `VACUUM` or Iceberg snapshot expiration).
