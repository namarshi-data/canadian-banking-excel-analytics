# When Overall Revenue Hides Branch Underperformance

*Portfolio case study using synthetic Canadian banking data*  
Namarshi Palit · Data Analyst · December 2026

> **8 of 18** branches missed their cumulative revenue targets, while total revenue beat target by \$209K

[Download the one-page PDF](case_study.pdf) · [Back to the project](../README.md)

## Business problem

An executive dashboard shows revenue ahead of target. That headline alone does not reveal whether performance is broadly strong or whether a few branches offset shortfalls elsewhere. A branch operations manager needs to understand where to investigate and whether missed targets are persistent.

## My approach

I prepared reporting data using Power Query, applied reconciliation controls and created an Excel dashboard using SUMIFS. I compared actual revenue with targets across 18 branches and 540 branch-month observations, examining both cumulative variance and the frequency of above-target months.

## Data checks

540 branch-month rows and total target and actual revenue (\$158.68M; \$158.89M) reconcile from raw to cleaned tables with zero variance; none of the workbook’s 26 controls failed.

## What I found

<img src="images/case_study_chart.png" width="460" alt="Diverging bar chart of cumulative revenue variance for 18 branches, with months above target out of 30. Ten branches are above target and eight below." />

- Total revenue exceeded target by \$208,977.99.
- Only 271 of 540 branch-months (50.2%) beat target.
- Quebec Sainte-Foy had the largest positive variance (about \$344K) and Toronto Downtown the largest negative (about \$213K).
- Toronto Downtown and Winnipeg Portage fell short by almost the same amount, but Toronto Downtown missed target in 21 of 30 months, including 8 in a row.

Cumulative variance identified where shortfalls occurred; monthly achievement showed how frequently branches exceeded target.

## Recommended action

Review the eight below-target branches using cumulative variance, monthly consistency and branch context together. Investigate target assumptions, branch size and local conditions before drawing conclusions about management performance. Use stronger-performing branches as comparison cases, while checking whether their results reflect repeatable practices or different operating conditions. **How I’d measure it:** monitor later target achievement alongside documented reasons for shortfalls.

## Business value demonstrated

The analysis reveals underperformance hidden by an aggregate KPI and supports a more focused branch review. It demonstrates a decision-support process; it does not claim that the dashboard increased revenue.

## Limitations

The data is synthetic. Revenue variance is not profit, and the analysis does not establish the causes of branch differences.
