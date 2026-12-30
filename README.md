# PRISM & SAA: Enterprise BI Modernization Playbook (MSTR & Cognos → Power BI / Direct Lake)

A structured, repeatable engineering methodology for migrating complex legacy BI estates (**MicroStrategy Reports/Documents** and **IBM Cognos**) to **Power BI Semantic Models & Microsoft Fabric Direct Lake**—paired with **SAA (Source-to-Analytics Assurance)** for end-to-end data quality and reconciliation.

---

## Why Legacy BI Migrations Fail

Most "lift-and-shift" migrations fail for three reasons:
1. **Migrating clutter:** Enterprises blindly rebuild 1,200 legacy reports when 60% are duplicates, unused, or slightly modified copies of the same base dataset.
2. **Broken semantic trust:** Rebuilding SQL logic inside individual visuals instead of centralized governed semantic models causes numbers to diverge from legacy MSTR/Cognos reports.
3. **CI/CD & Direct Lake pitfalls:** Teams ship monolithic `.pbix` files manually or forget that **Direct Lake semantic models do not auto-rebind** to QA/Prod lakehouses without M-parameter or deployment-pipeline rules.

---

## The PRISM 5-Stage Migration Pipeline

```mermaid
flowchart LR
    P["1. PARSE\nExtract legacy metadata,\nMSTR attributes/metrics,\nCognos FM & SQL lineage"] --> R["2. RATIONALIZE\nUsage telemetry, duplicate\nconsolidation, retire\ndead reports (40-60%)"]
    R --> I["3. INFER\nReverse-engineer grain,\nstar schema, RLS rules,\nand canonical KPI logic"]
    I --> S["4. SYNTHESIZE\nGenerate governed TMDL\nsemantic models (PBIP),\nDirect Lake bindings & DAX"]
    S --> M["5. MIGRATE & VALIDATE\nParallel run via SAA,\nautomated metric parity,\ncontrolled business cutover"]
```

---

## SAA: Source-to-Analytics Assurance (4-Layer Data Quality Model)

Every modernized Gold pipeline and semantic model is validated across four independent assurance layers before business cutover:

| Layer | What It Verifies | Failure Action |
| :--- | :--- | :--- |
| **1. Arrival** | Source files/mirrors landed within SLA window | Alert + halt downstream refresh |
| **2. Schema** | Column types, renames, non-breaking contract parity | Pre-flight block + hidden legacy column fallback |
| **3. Quality** | Null thresholds, referential integrity, business rules | Route bad rows to Quarantine table + log to Audit |
| **4. Volume & Parity** | Row-count bands + legacy vs. Power BI KPI reconciliation | Variance report (< 0.01% tolerance before sign-off) |

---

## Repository Structure

```text
prism-bi-migration-playbook/
├── README.md
├── docs/
│   ├── prism-methodology.md            # Detailed MSTR & Cognos rationalization and rebuild guide
│   ├── saa-data-assurance.md           # 4-layer data quality, quarantine & reconciliation patterns
│   └── direct-lake-cicd-tmdl.md        # PBIP + TMDL Git workflow & Direct Lake rebinding rules
└── templates/
    └── migration_complexity_matrix.csv # Scoring rubric for scoping MSTR/Cognos report backlogs
```

---

## Official References

- **Microsoft Learn — Power BI Project (PBIP) & Git Integration:** [learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview)
- **Microsoft Learn — Tabular Model Definition Language (TMDL):** [learn.microsoft.com/en-us/analysis-services/tmdl/tmdl-overview](https://learn.microsoft.com/en-us/analysis-services/tmdl/tmdl-overview)
- **Microsoft Learn — Direct Lake Semantic Models in Fabric:** [learn.microsoft.com/en-us/fabric/fundamentals/direct-lake-overview](https://learn.microsoft.com/en-us/fabric/fundamentals/direct-lake-overview)
- **Microsoft Learn — Fabric Deployment Pipelines & CI/CD Best Practices:** [learn.microsoft.com/en-us/fabric/cicd/best-practices-cicd](https://learn.microsoft.com/en-us/fabric/cicd/best-practices-cicd)
