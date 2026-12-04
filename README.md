# Canadian Banking Analytics in Excel

An Excel analytics workbook that transforms 10,766 rows of synthetic banking data into reconciled reporting tables, financial KPIs and branch-performance analysis using Power Query, PivotTables and the Analysis ToolPak.

**7 operational datasets · 43 duplicate rows removed · 26 reconciliation controls**

> Independent portfolio project using fictional Canadian banking data. Results describe the synthetic dataset, not a real bank. This repository contains the full workbook, documentation and screenshots.

**[One-page case study](docs/case_study.pdf):** total revenue beat target by $209K, yet 8 of 18 branches missed theirs by a combined $1.06M.

<p align="center">
  <a href="screenshots/dashboard.png"><img src="screenshots/dashboard.png" width="560" alt="Excel finance KPI dashboard with nine KPI cards, slicers and charts for customers, transactions, campaigns and branch revenue"></a>
  <br><em>Finance KPI dashboard (click to enlarge). More screenshots under <a href="#review-the-evidence">Review the evidence</a>.</em>
</p>

---

## At a glance

Reliable reporting starts with knowing which records belong in the analysis and which require investigation.

| Area | Project summary |
|---|---|
| Business problem | Prepare reliable customer, account, transaction and branch data for financial and operational reporting. |
| What I built | An Excel workflow covering profiling, cleaning, reconciliation, feature engineering, PivotTable analysis, statistical analysis and executive reporting. |
| Validation results | 26 controls: 18 passed, five passed with documented adjustments, three controlled exceptions and zero failed. |
| Tools | Microsoft Excel: Power Query (33 queries), the Data Model with DAX measures, PivotTables and PivotCharts with slicers and a timeline, dynamic-array formulas (FILTER, UNIQUE, LET, LAMBDA, XLOOKUP) and the Analysis ToolPak. |
| Available evidence | The full workbook in `workbook/`, plus dashboard, reconciliation, executive-summary and analysis screenshots. |

---

## Key findings

These findings describe the synthetic dataset. Proposed actions have not been implemented or measured in a real business.

| Finding | What it suggests |
|---|---|
| The branch network exceeded its revenue target by $209.0K overall, but 8 of 18 branches finished below their cumulative targets (PVT-07 in `24_PIVOT_ANALYSIS` lists each branch's target, actual revenue and variance). Quebec Sainte-Foy had the largest positive cumulative variance (about $344.2K) and Toronto Downtown the largest shortfall (about $212.8K). Toronto Downtown missed its monthly target in 21 of 30 months, including eight in a row from February to September 2025 ([persistence check](docs/branch_persistence_check.md)). | Review individual branch shortfalls and target-achievement frequency; the network total can conceal uneven performance. |
| 10 orphan accounts and 402 transactions with invalid account/customer relationships were excluded from reporting. | Investigate the relationship failures, retain exception records and rerun reconciliation after corrections. |
| Mobile Push had the highest observed campaign response rate at 11.6%, compared with 10.1% overall. | Check audience mix, campaign costs and sample sizes before testing a change in channel allocation. |
| Campaign responders recorded average spending uplift of $187.05, versus $17.28 for non-responders. | The difference is an observational association. A controlled experiment would help assess incremental campaign impact. |
| Exponential smoothing produced a July 2026 revenue baseline of approximately $5.41M. | Use it as a simple comparison baseline, with further validation before relying on it for planning. |

**Recommended next steps:** Investigate the excluded transactions and correct recoverable relationship issues before rerunning controls. Review branch shortfalls alongside branch size and target achievement, and test campaign-channel changes before reallocating budget.

---

## Business questions

- Where are customers, balances and lending exposures concentrated?
- Which branches are above or below revenue targets?
- Which campaign channels have stronger observed response rates?
- Which records should be excluded from reporting but retained for investigation?
- What do statistical comparisons and a short-term revenue baseline suggest?

---

## Dataset and scope

**Reporting date:** June 30, 2026
**Branch analysis:** 540 branch-month observations

| Operational dataset | Source rows |
|---|---:|
| Customers | 768 |
| Accounts | 1,287 |
| Transactions | 5,225 |
| Loans | 496 |
| Credit cards | 600 |
| Campaign responses | 1,850 |
| Branch monthly performance | 540 |
| **Total** | **10,766** |

Branch, product and province lookup tables support relationship validation. Source counts include duplicates and records subsequently excluded from reporting; they are not unique-customer counts.

---

## Data quality and reconciliation

| Control status | Count |
|---|---:|
| Passed | 18 |
| Passed with expected adjustment | 5 |
| Controlled exceptions | 3 |
| Failed | 0 |
| **Total** | **26** |

**Duplicate treatment:** Customer rows decreased from 768 to 750, removing 18 duplicate rows. Transaction rows decreased from 5,225 to 5,200, removing 25 duplicate rows.

**Relationship checks:** The reporting layer excludes 10 orphan accounts and 402 transactions with invalid account/customer relationships. Exceptions remain documented for investigation.

**Reconciliation:** Record counts and financial totals are compared against the expected effects of cleaning and reporting exclusions.

Zero failed controls does not mean every source record is valid. Three exception categories remain controlled; these can overlap and should not be summed as unique affected-record counts.

[View reconciliation checks](screenshots/reconciliation_checks.png)

---

## Dashboard metrics

| Synthetic portfolio metric | Reported value |
|---|---:|
| Customers | 750 |
| Reporting accounts | 1,277 |
| Current account balance | CAD $15.2M |
| Absolute transaction volume | CAD $18.6M |
| Loan balance | CAD $30.6M |
| Credit card balance | CAD $2.1M |
| Weighted card utilization | 33.8% |
| Campaign response rate | 10.1% |
| Branch revenue variance | +CAD $209.0K |

**Metric definitions and scope:**

- Transaction volume is the sum of absolute debit and credit values—not net cash flow or revenue.
- Account and transaction metrics use the documented CAD scope where multiple currencies exist.
- Branch revenue variance is actual revenue minus target revenue across the reporting period.
- Reconciliation totals can use different data layers and signed amounts, so they are not directly comparable with absolute dashboard transaction volume.

---

## Statistical analysis

| Method | Result or application | Interpretation |
|---|---|---|
| Descriptive statistics and histogram | Strongly right-skewed transaction values | Investigate extreme values before treating them as errors. |
| Correlation | Associations among customer financial attributes | Correlation does not establish causation. |
| Multiple regression | Adjusted R² ≈ 0.932 across 540 branch-month observations; target revenue is the only statistically significant predictor in the fitted model | In-sample fit is not proof of forecast accuracy or causal impact. |
| Welch's t-test | Average recorded spending uplift of $187.05 for responders versus $17.28 for non-responders; p < 0.001 | An observational comparison, not a randomized estimate of campaign effectiveness. |
| One-way ANOVA | Provincial comparison: F(9, 530) = 36.660; p < 0.001 | Repeated branch observations weaken independence assumptions; pairwise comparisons require further testing. |
| Three-month moving average | Smoothed monthly revenue | Supports descriptive trend monitoring. |
| Exponential smoothing | July 2026 baseline ≈ $5.41M; historical MAPE ≈ 3.3% across 29 comparison periods | Historical one-period errors, not an independently held-out accuracy estimate. |
| Rank and percentile | Cumulative branch revenue comparisons | Rankings do not adjust for branch size, costs or market potential. |

Regression and ANOVA require caution because observations repeat across branches over time. The smoothing baseline does not explicitly model seasonality, structural changes or external drivers.

---

## How I built it

1. **Defined the scope:** Documented business questions, table grain, keys and quality rules.
2. **Profiled the sources:** Identified duplicates, missing values, inconsistent formats and relationship issues.
3. **Prepared the data:** Used Power Query to standardize fields, validate lookups and remove documented duplicate copies.
4. **Separated reporting from exceptions:** Maintained raw, cleaned and reporting layers while retaining invalid records for investigation.
5. **Reconciled outputs:** Compared row counts and financial totals against documented adjustments.
6. **Created analytical features:** Customer bands, account activity indicators, transaction summaries, lending indicators, card utilization, campaign metrics and branch variances.
7. **Communicated findings:** Built PivotTables, statistical analyses, a KPI dashboard and an executive summary.

Power Query transformations rerun when the queries are refreshed. Analysis ToolPak outputs are static and must be rerun after material source-data changes.

---

## Review the evidence

| Screenshot | What to review |
|---|---|
| [Finance KPI dashboard](screenshots/dashboard.png) | Portfolio metrics and management reporting |
| [Reconciliation checks](screenshots/reconciliation_checks.png) | Control outcomes, adjustments and exceptions |
| [Executive summary](screenshots/executive_summary.png) | Findings, recommendations and methodology |
| [Pivot analysis](screenshots/pivot_analysis.png) | Customer, product, channel, lending and branch comparisons |
| [Statistical analysis](screenshots/toolpak_statistical_analysis.png) | Tests, models, smoothing and interpretation |

Open the images at full resolution to inspect the supporting tables.

---

## Limitations

- **Synthetic data:** Findings demonstrate analytical methods and do not describe an actual bank.
- **Observational comparisons:** Campaign-response differences do not establish campaign effectiveness.
- **Repeated observations:** Branch-month regression and ANOVA may violate independence assumptions, making significance estimates unreliable.
- **Forecasting scope:** The smoothing baseline requires further validation before operational use.

---

## Workbook access

The full workbook is [`workbook/canadian_banking_excel_analytics.xlsx`](workbook/canadian_banking_excel_analytics.xlsx). All of its data is synthetic, so it can be shared openly.

Download it and open it in Microsoft Excel to inspect the Power Query steps, formulas, PivotTables, reconciliation controls and Analysis ToolPak outputs behind every figure in this README.

---

## About the author

**Namarshi Palit**
Data Analyst focused on financial reporting, business intelligence, data quality and reconciliation.

[GitHub](https://github.com/namarshi-data) · [LinkedIn](https://www.linkedin.com/in/namarshi-palit-1a9534186) · [Email](mailto:namarshi.palit.official@gmail.com)

*Independent project with no affiliation to a Canadian bank or financial institution. No real customer or confidential banking data is included.*
