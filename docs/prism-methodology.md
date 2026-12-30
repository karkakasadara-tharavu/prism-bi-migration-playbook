# PRISM Methodology: Rationalizing MSTR & Cognos Estates

## Stage 1: Parse
- Export inventory metadata: report IDs, last-90-day execution counts, owner groups, underlying tables/views, filters, prompts, and calculated metrics.
- For **MicroStrategy (MSTR)**: separate **Schema Objects** (Attributes, Facts, Hierarchies) from **Application Objects** (Metrics, Prompts, Multi-layered Report Services Documents / Dossiers).
- For **IBM Cognos**: inspect Framework Manager packages, query subjects, bursting schedules, and custom SQL overrides.

## Stage 2: Rationalize
Never migrate 1-to-1. Classify every legacy asset into one of four buckets:
1. **Retire:** Zero runs in 90–180 days (confirm with business owner, archive definition, do not rebuild).
2. **Consolidate:** 5–15 parameterized variations of the same report → replace with **1 governed Power BI report** using slicers, bookmarks, and Row-Level Security.
3. **Standardize (Tier-1 Core):** High-visibility executive or operational dashboards → rebuild on certified Direct Lake / Import semantic models.
4. **Defer / Paginated:** Pixel-perfect regulatory printouts or 100k-row data dumps → move to **Power BI Paginated Reports** or direct curated lakehouse exports.

## Stage 3: Infer
- Identify true fact granularity and eliminate legacy snowflake joins or report-level SQL workarounds.
- Map legacy security groups (MSTR Security Filters / Cognos Security Views) to centralized **Power BI RLS roles** driven by security bridge tables.

## Stage 4: Synthesize
- Author semantic models in **Power BI Project (`.pbip`) + TMDL** format under Git version control so tables, relationships, measures, and RLS roles are peer-reviewed like application code.
- Enforce **one certified semantic model per business domain** feeding multiple thin reports.

## Stage 5: Migrate & Validate
- Execute a **parallel run** comparing legacy MSTR/Cognos outputs against Power BI across key fiscal periods and regional slices.
- Sign off cutover only when SAA variance checks pass and business stewards confirm parity.
