# Loan Default Analysis and Risk Dashboard

**Domain:** Banking & Finance | **Stack:** Python (`pandas`, `numpy`, `matplotlib`, `seaborn`), Oracle SQL (Star Schema DDL, SQL\*Loader, Window Queries & Views), Power BI (DAX & Power Query M), Interactive HTML Dashboard

An end-to-end, reconciled credit risk analytics project built on a **10,000-loan public Lending Club vintage (`Q1 2018`)**. The pipeline audits and remediates real borrower data anomalies, engineers deterministic composite risk bands (`RB1`–`RB4`), reconciles default rates across Python and SQL with zero discrepancy, and delivers interactive multi-drill-down risk dashboards.

---

## Key Portfolio Metrics (Reconciled Across Raw CSV, Python & SQL)

| KPI | Verified Value |
|---|---:|
| **Total Originated Loans** | `10,000` |
| **Total Loan Volume** | `\$163,619,225.00` |
| **Defaulted Loans (`Charged Off` + `Late`)** | `111` (`1.11%` default rate) |
| **Strict Default Loans (`Charged Off` + `Late 31-120`)** | `73` (`0.73%`) |
| **At-Risk Loans Incl. Grace Period** | `178` (`1.78%`) |
| **Exposure at Default (EAD)** | `\$1,822,734.25` |
| **Risk Lift (`RB1` vs `RB4`)** | `6.6x` (`0.36%` -> `2.39%`) |

---

## Repository Structure

```text
Loan_Risk_Project/
├── data/
│   ├── raw/
│   │   └── loans_full_schema.csv           # Public Lending Club vintage (10,000 x 55)
│   └── processed/
│       ├── loans_cleaned.csv               # Cleaned analytical table (10,000 x 87)
│       └── warehouse/                      # Normalized star-schema CSVs (6 tables)
├── docs/
│   ├── 01_problem_statement_and_kpis.md                   # Business problem, formulas & risk band rules
│   ├── 02_star_schema_diagram.md                          # Mermaid Star Schema ER diagram & dictionary
│   ├── 03_demo_video_script.md                            # 4-minute walkthrough recording script
│   ├── PROJECT_DOCUMENTATION.md                           # Full project specification & technical report
│   ├── Loan_Default_Analysis_Project_Documentation.docx   # Formatted Word project report
│   └── Loan_Default_Analysis_Project_Documentation.pdf    # Print-ready PDF project report
├── notebooks/
│   └── 01_loan_default_eda_and_cleaning.ipynb
├── powerbi/
│   ├── Loan_Risk_Dashboard.pbix            # Complete Power BI dashboard (3 pages, 5 slicers, 3 drill-downs + drill-through)
│   ├── DAX_Measures.dax                    # Complete Power BI DAX measure library
│   ├── power_query_m_scripts.m             # Power Query M import scripts
│   └── POWER_BI_BUILD_GUIDE.md             # Step-by-step .pbix assembly & 3 drill-downs
├── dashboard/
│   └── loan_risk_dashboard.html            # Offline interactive HTML dashboard (slicers + 3 drill-downs)
├── reports/
│   ├── 01_data_quality_report.md           # Audit of 24 zero-income joint apps, DTI, LTI & statuses
│   ├── 01_data_quality_report.pdf          # Standalone PDF version of Data-Quality Report
│   ├── 02_insights_summary.md              # Executive findings & underwriting recommendations
│   ├── 02_insights_summary.pdf             # Standalone PDF version of Insights Summary
│   ├── reconciliation_report.md            # 28-segment Python vs. SQL parity proof
│   ├── reconciliation_report.pdf           # Standalone PDF version of Reconciliation Report
│   ├── reconciliation_summary.csv
│   ├── audit_metrics.json
│   └── figures/                            # 5 publication-grade EDA & risk PNG charts
├── sql/oracle/
│   ├── 01_ddl_star_schema.sql              # Oracle DDL (PKs, FKs, CHECKs, indexes)
│   ├── 02_load_data.sql                    # Reference MERGE & integrity verification
│   ├── 03_risk_band_queries.sql            # Grade, income, purpose & risk-band queries
│   ├── 04_reporting_views.sql              # Views for Power BI consumption
│   └── sqlldr_control_files/               # SQL*Loader .ctl files for all 6 tables
├── src/
│   ├── clean_and_engineer.py               # ETL cleaning, risk scoring & star-schema export
│   ├── reconcile_tools.py                  # Cross-tool SQLite/Oracle-parity reconciliation
│   └── generate_visuals_and_dashboard.py   # Chart & interactive HTML dashboard generator
└── tests/
    └── test_data_quality_and_pipeline.py   # Automated unit & edge-case tests
```

---

## Quickstart & Verification

Run the complete pipeline, unit tests, cross-tool reconciliation, and visual/dashboard generation from the project root:

```powershell
# 1. Clean raw data, engineer risk bands, and export star-schema tables
python src/clean_and_engineer.py

# 2. Run unit & edge-case tests (missing income, extreme loan amounts, messy statuses)
python -m unittest discover -s tests -v

# 3. Reconcile Raw CSV vs. Python vs. SQL Star Schema across all 28 segments
python src/reconcile_tools.py

# 4. Generate EDA charts and interactive HTML dashboard
python src/generate_visuals_and_dashboard.py
```

---

## Deliverables Checklist

- [x] **Problem Statement & KPI Definitions:** [docs/01_problem_statement_and_kpis.md](docs/01_problem_statement_and_kpis.md)
- [x] **Star-Schema ER Diagram:** [docs/02_star_schema_diagram.md](docs/02_star_schema_diagram.md)
- [x] **Python Cleaning Script & EDA Notebook:** [src/clean_and_engineer.py](src/clean_and_engineer.py) & [notebooks/01_loan_default_eda_and_cleaning.ipynb](notebooks/01_loan_default_eda_and_cleaning.ipynb)
- [x] **Automated Edge-Case Test Suite:** [tests/test_data_quality_and_pipeline.py](tests/test_data_quality_and_pipeline.py)
- [x] **Oracle SQL Scripts (DDL, Load, Queries, Views):** [sql/oracle/](sql/oracle/)
- [x] **Cross-Tool Reconciliation Report:** [reports/reconciliation_report.md](reports/reconciliation_report.md) & [reports/reconciliation_report.pdf](reports/reconciliation_report.pdf)
- [x] **Data-Quality Report & Insights Summary:** [reports/01_data_quality_report.md](reports/01_data_quality_report.md) ([PDF](reports/01_data_quality_report.pdf)) & [reports/02_insights_summary.md](reports/02_insights_summary.md) ([PDF](reports/02_insights_summary.pdf))
- [x] **Interactive Dashboard & Power BI Build Kit:** [dashboard/loan_risk_dashboard.html](dashboard/loan_risk_dashboard.html), [powerbi/DAX_Measures.dax](powerbi/DAX_Measures.dax), [powerbi/POWER_BI_BUILD_GUIDE.md](powerbi/POWER_BI_BUILD_GUIDE.md)
- [x] **Power BI Dashboard (`.pbix`):** [powerbi/Loan_Risk_Dashboard.pbix](powerbi/Loan_Risk_Dashboard.pbix) (3 pages: *Executive Overview*, *Risk Matrix & Trends*, *Loan Detail* drill-through, 6 KPI cards, 5 slicers, 3 drill-downs)
- [x] **Full Project Documentation (MD / DOCX / PDF):** [docs/PROJECT_DOCUMENTATION.md](docs/PROJECT_DOCUMENTATION.md), [docs/Loan_Default_Analysis_Project_Documentation.docx](docs/Loan_Default_Analysis_Project_Documentation.docx), [docs/Loan_Default_Analysis_Project_Documentation.pdf](docs/Loan_Default_Analysis_Project_Documentation.pdf)
- [ ] **Demo Video Recording:** Use [docs/03_demo_video_script.md](docs/03_demo_video_script.md) to record your 3–4 minute walkthrough.
