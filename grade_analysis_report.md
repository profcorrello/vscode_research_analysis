# Grade Analysis Report: Control vs Test Sections

## Overview

This report summarizes the analysis of **Overall Grade** distributions comparing **control (Ctrl)** sections against **test** sections for CIS 120 (2026 terms). The analysis is implemented in [`grade_analysis.ipynb`](grade_analysis.ipynb).

## Workflow

The analysis follows these steps:

1. **Import** — Load `pandas`, `seaborn`, `matplotlib`, and `pathlib`.
2. **Load data** — Glob all six `*_cleaned.csv` files in the project directory and load each into a dataframe, keeping only the `Overall Grade` column.
3. **Group by filename** — Combine all dataframes whose filename contains `Ctrl` into `ctrl_df` (3 sections, 93 students), and all files containing `Test` into `test_df` (2 sections, 48 students). Each row carries a `Group` label identifying its source section.
4. **Compare** — Merge both frames with an `Is Test` flag, summarize each group with `describe()`, and visualize the distributions with a boxplot and KDE histograms.

### Source Data

| Group | Sections | Students (n) |
|---|---|---|
| Ctrl | `Sect_01_Winter_Ctrl_..._W01` (26), `Sect_02_Ctrl_..._F02` (26), `Sect_02_Winter_Ctrl_..._W02X` (22), `Sect_02_Winter_Ctrl_..._W05` (19) | 93 |
| Test | `Sect_01_Test_..._F01` (28), `Sect_03_Test_..._F04X` (20) | 48 |

## Results

| Statistic | Ctrl | Test |
|---|---:|---:|
| Count | 93 | 48 |
| Mean | 76.30 | 92.03 |
| Std Dev | 21.23 | 9.79 |
| Min | 14.75 | 46.29 |
| 25th percentile | 67.76 | 90.43 |
| Median | 83.88 | 95.48 |
| 75th percentile | 91.25 | 97.80 |
| Max | 99.06 | 99.76 |

### Key Findings

- **Test sections scored substantially higher.** The test group mean (92.03) is ~15.7 points above the control mean (76.30); the median difference is ~11.6 points.
- **Test sections show much less variance.** Std dev is 9.79 for test vs 21.23 for control, and the control group's minimum grade (14.75) is dramatically lower than the test group's minimum (46.29).
- **Distributions differ in shape.** The control distribution is wide and spread across the full grade range, while the test distribution is heavily concentrated at the high end (skewed left, with the bulk of students above 90).

### Visualization

![Overall Grade: Ctrl vs Test](grade_comparison.png)

## Conclusion

Test sections consistently outperformed control sections on Overall Grade, with higher central tendency and far less spread. Caveats: the groups are unbalanced (93 vs 48 students), sections are not randomly assigned, and this is observational data — so the difference cannot be attributed causally to the intervention without further analysis (e.g., a significance test such as Mann-Whitney U or a t-test).