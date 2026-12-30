# Direct Lake CI/CD with PBIP & TMDL

## 1. Source Control Pattern (PBIP + TMDL)
- Always store Power BI semantic models and reports in **`.pbip` (Power BI Project)** format with **TMDL (Tabular Model Definition Language)** enabled.
- TMDL splits tables, relationships, measures, and security roles into individual human-readable text files—enabling clean Git diffs, Pull Request reviews, and parallel multi-developer work without binary `.pbix` merge conflicts.

## 2. Solving the Direct Lake Rebinding Challenge
By default, **Direct Lake semantic models do not automatically rebind** to target-stage lakehouses during deployment—meaning a model promoted from Dev to Prod can accidentally keep querying the Dev Lakehouse.

Use one of two Microsoft-recommended patterns:
- **Pattern A — Direct Lake on OneLake (M Parameters + Deployment Rules):**
  Parameterize the OneLake `workspace_id` and `lakehouse_id` in Power Query (M) expressions inside TMDL, and configure **Fabric Deployment Pipeline parameter rules** (or CI/CD API overrides) to swap IDs automatically across `Dev → Test → Prod`.
- **Pattern B — Direct Lake on SQL (Data Source Rules):**
  When using the SQL analytics endpoint, apply **Deployment Pipeline Data Source Rules** to redirect the connection string to each environment's target endpoint.

## 3. Production Guardrails
- **Git Integration for CI, Deployment Pipelines / APIs for CD:** Feature branches merge into `main` via PR review; releases promote through locked Test and Production workspaces via automated pipelines.
- **No Cross-Environment Contamination:** Validate via automated post-deploy checks that Prod semantic models never reference Dev/Test workspace IDs.
- **Controlled Schema Evolution:** When introducing breaking column type shifts in Direct Lake, coordinate Delta table schema updates and model metadata refreshes (using explicit approval/purge flags where required) within a single release window.
