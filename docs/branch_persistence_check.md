# Branch persistence check

**Question:** are branch revenue shortfalls persistent, or the result of a few bad months?

The [case study](case_study.pdf) reports that Toronto Downtown missed its monthly revenue target in 21 of 30 months, including eight months in a row. This page shows where those figures come from.

## Source and method

- **Data:** table `tbl_branch_monthly_features` on sheet `23_BRANCH_MONTHLY_FEATURES` of the [workbook](../workbook/canadian_banking_excel_analytics.xlsx): 540 rows, 18 branches × 30 consecutive months (January 2024 – June 2026). Every branch has all 30 months.
- **Measure:** `revenue_performance_flag` marks each branch-month as Above Target or Below Target (actual revenue vs target revenue).
- **Calculation:** for each branch, months are put in date order; *months below target* counts Below Target rows, and *longest run* is the longest sequence of consecutive Below Target months.
- The figures below were calculated from the workbook table in Python (pandas). The formulas in the next section reproduce them in Excel.
- Where a branch has two runs of the same length, the table shows the earlier one.

## Reproduce in Excel (Microsoft 365)

Months below target (returns 21 for Toronto Downtown):

```
=COUNTIFS(tbl_branch_monthly_features[branch_name],"Toronto Downtown",
          tbl_branch_monthly_features[revenue_performance_flag],"Below Target")
```

Longest run of consecutive months below target (returns 8 for Toronto Downtown):

```
=LET(b,"Toronto Downtown",
     flags,FILTER(tbl_branch_monthly_features[revenue_performance_flag],tbl_branch_monthly_features[branch_name]=b),
     months,FILTER(tbl_branch_monthly_features[month],tbl_branch_monthly_features[branch_name]=b),
     MAX(SCAN(0,SORTBY(flags,months),LAMBDA(a,v,IF(v="Below Target",a+1,0)))))
```

`SCAN` keeps a running count that adds 1 for each Below Target month and resets to 0 after an Above Target month; `MAX` returns the longest run. Replace the branch name to check another branch.

## Results by branch

Sorted by cumulative variance (actual minus target revenue over 30 months).

| Branch | Cumulative variance | Months below target (of 30) | Longest run below target | Run dates |
|---|---:|---:|---:|---|
| Toronto Downtown | −$212,808 | 21 | 8 | February 2025 – September 2025 |
| Winnipeg Portage | −$212,427 | 16 | 6 | September 2025 – February 2026 |
| Montreal Centre-Ville | −$210,409 | 16 | 3 | April 2024 – June 2024 |
| Hamilton Harbour | −$165,460 | 18 | 3 | July 2025 – September 2025 |
| Ottawa ByWard | −$131,753 | 17 | 9 | February 2024 – October 2024 |
| Vancouver Robson | −$47,071 | 19 | 10 | October 2024 – July 2025 |
| Surrey Central | −$43,280 | 16 | 6 | August 2024 – January 2025 |
| Halifax Spring Garden | −$32,239 | 16 | 4 | March 2024 – June 2024 |
| Charlottetown Queen | +$10,875 | 14 | 3 | October 2024 – December 2024 |
| Mississauga Centre | +$37,671 | 12 | 4 | February 2026 – May 2026 |
| Calgary Beltline | +$51,604 | 15 | 4 | November 2024 – February 2025 |
| Victoria Harbour | +$82,933 | 11 | 2 | October 2024 – November 2024 |
| Saskatoon Midtown | +$91,573 | 14 | 4 | November 2024 – February 2025 |
| Brampton Queen | +$97,220 | 13 | 3 | February 2025 – April 2025 |
| St Johns Water | +$135,266 | 15 | 3 | April 2024 – June 2024 |
| Moncton Main | +$155,941 | 11 | 4 | October 2025 – January 2026 |
| Edmonton Jasper | +$257,135 | 13 | 2 | December 2024 – January 2025 |
| Quebec Sainte-Foy | +$344,206 | 12 | 3 | July 2025 – September 2025 |

**What this adds to cumulative variance:**
- Toronto Downtown and Winnipeg Portage have almost the same cumulative shortfall (about $213K and $212K), but Toronto Downtown missed target in 21 months, including eight in a row (February – September 2025). Winnipeg Portage missed in 16 months, with a longest run of six.
- Vancouver Robson's shortfall is small ($47K), yet it has the longest run of any branch: ten consecutive months below target. Cumulative variance alone would not flag it.

These counts describe the synthetic data. They show how often and how consistently targets were missed, not why.

## Toronto Downtown, month by month

| Month | Target revenue | Actual revenue | Variance | Result | Run below target |
|---|---:|---:|---:|---|---:|
| Jan 2024 | $245,959.64 | $260,813.07 | +$14,853 | Above Target |  |
| Feb 2024 | $255,664.73 | $227,190.92 | −$28,474 | Below Target | 1 |
| Mar 2024 | $246,200.47 | $233,835.39 | −$12,365 | Below Target | 2 |
| Apr 2024 | $256,060.90 | $255,990.94 | −$70 | Below Target | 3 |
| May 2024 | $247,652.20 | $258,899.14 | +$11,247 | Above Target |  |
| Jun 2024 | $254,141.30 | $227,644.95 | −$26,496 | Below Target | 1 |
| Jul 2024 | $239,935.25 | $248,394.14 | +$8,459 | Above Target |  |
| Aug 2024 | $241,848.48 | $247,730.51 | +$5,882 | Above Target |  |
| Sep 2024 | $230,236.78 | $201,664.82 | −$28,572 | Below Target | 1 |
| Oct 2024 | $230,746.16 | $216,758.76 | −$13,987 | Below Target | 2 |
| Nov 2024 | $238,509.96 | $156,212.59 | −$82,297 | Below Target | 3 |
| Dec 2024 | $230,506.01 | $240,932.76 | +$10,427 | Above Target |  |
| Jan 2025 | $236,027.38 | $264,517.64 | +$28,490 | Above Target |  |
| Feb 2025 | $243,864.74 | $230,384.63 | −$13,480 | Below Target | 1 |
| Mar 2025 | $254,651.45 | $219,922.83 | −$34,729 | Below Target | 2 |
| Apr 2025 | $249,890.64 | $242,111.40 | −$7,779 | Below Target | 3 |
| May 2025 | $257,855.78 | $232,533.75 | −$25,322 | Below Target | 4 |
| Jun 2025 | $242,391.60 | $222,120.21 | −$20,271 | Below Target | 5 |
| Jul 2025 | $242,415.24 | $221,479.48 | −$20,936 | Below Target | 6 |
| Aug 2025 | $230,197.42 | $219,633.63 | −$10,564 | Below Target | 7 |
| Sep 2025 | $236,651.81 | $203,685.75 | −$32,966 | Below Target | 8 |
| Oct 2025 | $232,903.68 | $272,274.40 | +$39,371 | Above Target |  |
| Nov 2025 | $230,933.47 | $224,351.69 | −$6,582 | Below Target | 1 |
| Dec 2025 | $244,122.89 | $286,176.03 | +$42,053 | Above Target |  |
| Jan 2026 | $240,475.55 | $232,456.46 | −$8,019 | Below Target | 1 |
| Feb 2026 | $254,251.45 | $295,887.91 | +$41,636 | Above Target |  |
| Mar 2026 | $257,263.79 | $256,125.49 | −$1,138 | Below Target | 1 |
| Apr 2026 | $263,819.21 | $246,357.92 | −$17,461 | Below Target | 2 |
| May 2026 | $255,824.30 | $241,713.29 | −$14,111 | Below Target | 3 |
| Jun 2026 | $242,124.17 | $232,517.69 | −$9,606 | Below Target | 4 |
