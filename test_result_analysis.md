# SQL Assignment Time-to-Complete Analysis

## Overview

This report summarizes the analysis performed in `test_results_analysis.ipynb` on two SQL assignment datasets:

- **CIS 120A F01** — `CIS_120A_F01_sql_assignment_cleaned.csv`
- **CIS 120A F04X** — `CIS_120A_F04X_sql_assignment_cleaned.csv`

Both datasets contain each student's `Grade`, `Date Opened`, `First Attempt Start Date`, and `Last Attempt Submission Date`.

## Methodology

1. **Data combination**: The two CSVs were loaded and combined into a single dataframe, with an added `Assignment` column to distinguish the source (F01 vs F04X).
2. **Time calculation**: A new column, `Days to Complete`, was calculated as the difference between the `Last Attempt Submission Date` and the `Date Opened` (in days).
3. **Filtering**: The analysis was restricted to rows with a **Grade > 0** — i.e., students who actually submitted work for a grade. Rows with no submission (and no recorded grade) were excluded.
4. **Visualization**: The distribution of `Days to Complete` was plotted as a histogram.

## Findings

### Time to Complete (Days) — Graded Submissions Only

| Assignment | n | Mean | Std | Min | 25% | Median (50%) | 75% | Max |
|------------|---|------|-----|-----|-----|--------------|-----|-----|
| F01  | 15 | 4.92 | 4.19 | 0.006 | 1.54 | 4.97 | 7.97 | 14.27 |
| F04X | 6  | 3.86 | 4.28 | 0.015 | 0.55 | 2.64 | 6.03 | 10.86 |

### Key Observations

- **Wide variability**: Completion times range from under one day to over two weeks for both assignments, with large standard deviations relative to the means — student behavior is highly dispersed rather than concentrated.
- **F04X is completed somewhat faster**: The median time to complete F04X (2.64 days) is roughly half that of F01 (4.97 days), though this is based on a smaller sample (n = 6 vs. n = 15) and should be interpreted with caution.
- **Many quick completions, some long tails**: The quartile spread (25%–75%) is large for both assignments, indicating a mix of students who completed the assignment within a day of opening it and students who waited over a week.

## Visualization

Distribution of time to complete the assignment (days from Date Opened to last attempt submission, Grade > 0):

![Time to Complete Assignment](days_to_complete.png)

## Notes and Limitations

- The F04X graded sample is small (n = 6), so its statistics are less reliable than F01's (n = 15).
- "Days to Complete" measures elapsed calendar time between opening the assignment and the final submission, not active working time.

## Reproducibility

All steps are documented in [`test_results_analysis.ipynb`](test_results_analysis.ipynb), which can be re-executed to regenerate the statistics and the histogram (`days_to_complete.png`).