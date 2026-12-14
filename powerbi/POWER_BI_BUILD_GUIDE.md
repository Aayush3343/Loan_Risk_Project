# Power BI Desktop Build Guide (`Loan_Risk_Dashboard.pbix`)

> **Note:** An offline interactive HTML version of this exact dashboard with live slicers and 3 drill-downs is already generated at [dashboard/loan_risk_dashboard.html](../dashboard/loan_risk_dashboard.html). Use this guide in **Power BI Desktop** to save the native `.pbix` file (`powerbi/Loan_Risk_Dashboard.pbix`).

---

## 1. Data Loading (Star Schema)

Connect Power BI Desktop to either:
- **Option A (CSV Warehouse):** `data/processed/warehouse/*.csv` using [powerbi/power_query_m_scripts.m](power_query_m_scripts.m), **OR**
- **Option B (Oracle Database):** DirectQuery / Import from the reporting views in [sql/oracle/04_reporting_views.sql](../sql/oracle/04_reporting_views.sql).

### Model Relationships (Single-Direction `1 -> *`)
- `dim_borrower[borrower_id]` (1) -> `fact_loans[borrower_id]` (*)
- `dim_loan_product[product_id]` (1) -> `fact_loans[product_id]` (*)
- `dim_risk_band[risk_band_id]` (1) -> `fact_loans[risk_band_id]` (*)
- `dim_loan_status[status_id]` (1) -> `fact_loans[status_id]` (*)
- `dim_date[date_key]` (1) -> `fact_loans[date_key]` (*)

---

## 2. Add DAX Measures

Create a `_Measures` table (Enter Data -> blank table) and paste all measures from [powerbi/DAX_Measures.dax](DAX_Measures.dax).

---

## 3. Report Pages, KPI Cards, Slicers & 3 Required Drill-Downs

### Page 1: Executive Portfolio & Risk Overview
- **Top KPI Cards (6):**
  1. `Total Loans` (`10,000`)
  2. `Total Loan Volume` (`$163.62M`)
  3. `Default Rate %` (`1.11%`)
  4. `Defaulted Loans` (`111`)
  5. `Exposure at Default` (`$1.82M`)
  6. `Weighted Avg Interest Rate %` (`12.43%` unweighted / weighted by principal)
- **Global Slicers (5):** `dim_loan_product[grade]`, `dim_borrower[income_band]`, `dim_loan_product[loan_purpose_clean]`, `dim_risk_band[risk_band_name]`, `dim_loan_product[term]`
- **Drill-Down Visual 1 (Line & Clustered Column Chart):**
  - Axis Hierarchy: `dim_loan_product[grade]` -> `dim_loan_product[sub_grade]` -> `dim_loan_product[loan_purpose_clean]`
  - Column Values: `[Total Loans]` | Line Values: `[Default Rate %]`
- **Drill-Down Visual 2 (Clustered Bar Chart):**
  - Axis Hierarchy: `dim_risk_band[risk_band_name]` -> `dim_borrower[income_band]` -> `dim_borrower[homeownership]`
  - Values: `[Default Rate %]`, Tooltips: `[Defaulted Loans]`, `[Exposure at Default]`

### Page 2: Geographic, Purpose & Vintage Drill-Down
- **Drill-Down Visual 3 (Stacked Bar / Filled Map + Bar):**
  - Axis Hierarchy: `dim_date[issue_month]` -> `dim_borrower[state]` -> `dim_loan_status[loan_status_clean]`
  - Values: `[Default Rate %]`, `[Exposure at Default]`
- **Matrix Visual:** Rows = `grade`, Columns = `income_band`, Values = `[Default Rate %]` (conditional formatting red-yellow-green).

### Page 3: Loan-Level Drill-Through Detail Page
- Add `dim_loan_product[grade]` and `dim_risk_band[risk_band_name]` as **Drill-through filters**.
- Table Columns: `fact_loans[loan_id]`, `dim_loan_product[sub_grade]`, `dim_loan_product[loan_purpose_clean]`, `dim_borrower[income_band]`, `fact_loans[loan_amount]`, `fact_loans[effective_dti]`, `fact_loans[risk_score]`, `dim_loan_status[loan_status_clean]`, `fact_loans[exposure_at_default]`.

---

## 4. Verification Checklist Before Saving `.pbix`
- Confirm unfiltered cards match [reports/reconciliation_report.md](../reports/reconciliation_report.md): `10,000` loans, `111` defaults, `1.11%` default rate, `$1,822,734.25` EAD.
- Save final workbook as `powerbi/Loan_Risk_Dashboard.pbix`.
