<a href="case_study.pdf"><img src="images/case_study_page.png" alt="When Overall Revenue Hides Branch Underperformance. $1.06M in shortfalls at 8 of 18 branches, hidden inside a revenue total that beat target by $209K. Portfolio case study using synthetic Canadian banking data." width="100%"></a>

[Open the PDF](case_study.pdf) · [Back to the project](../README.md)

<details>
<summary><b>Text version</b></summary>

## Business problem

An executive dashboard shows revenue ahead of target. That headline alone does not reveal whether performance is broadly strong or whether a few branches offset shortfalls elsewhere. A branch operations manager needs to understand where to investigate and whether missed targets are persistent.

## My approach

I prepared reporting data using Power Query, applied reconciliation controls and created an Excel dashboard using SUMIFS. I compared actual revenue with targets across 18 branches and 540 branch-month observations, examining both cumulative variance and the frequency of above-target months.

## Data checks

540 branch-month rows and total target and actual revenue (\$158.68M; \$158.89M) reconcile from raw to cleaned tables with zero variance; none of the workbook’s 26 controls failed.

## What I found

<img src="images/case_study_chart.png" width="560" alt="Diverging bar chart of cumulative revenue variance for 18 branches, with months above target out of 30. Ten branches are above target and eight below." />

- Total revenue exceeded target by \$208,977.99.
- Eight of 18 branches missed their cumulative targets by a combined \$1.06M; the other ten exceeded theirs by \$1.26M.
- Only 271 of 540 branch-months (50.2%) beat target.
- Quebec Sainte-Foy had the largest positive variance (about \$344K) and Toronto Downtown the largest negative (about \$213K).
- Toronto Downtown and Winnipeg Portage fell short by almost the same amount, but Toronto Downtown missed target in 21 of 30 months, including 8 in a row.

## Decision supported & expected benefit

Branch operations can prioritize investigation of the eight branches below cumulative target, starting with Toronto Downtown’s repeated misses. Finance can show both the \$209K net surplus and \$1.06M in below-target branch variances.

## Recommended action

Review the eight below-target branches using cumulative variance, monthly consistency and branch context together. Investigate target assumptions, branch size and local conditions before drawing conclusions about management performance. Use stronger-performing branches as comparison cases, while checking whether their results reflect repeatable practices or different operating conditions. **How I’d measure it:** monitor later target achievement alongside documented reasons for shortfalls.

## Limitations

The data is synthetic. Revenue variance is not profit, the analysis does not establish the causes of branch differences, and it does not claim the dashboard increased revenue.

</details>
