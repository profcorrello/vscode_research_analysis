# CIS 120 Research Analysis

An educational-research analysis of **CIS 120 (2026 terms)** course data, examining final grade distributions across sections, control-vs-test section outcomes, and student engagement with a SQL assignment. Analyses are implemented in Jupyter notebooks (pandas / seaborn / matplotlib) and managed with [uv](https://docs.astral.sh/uv/).

## Research Questions

1. **Do average grades improve over time across the six course sections?**
2. **How do test sections compare to control sections?**
3. **How long do students take to complete the SQL assignment?**

## Key Findings

- **No improvement trend over time — section identity dominates.** Section means zig-zag (93.4 → 69.7 → 80.1 → 61.0 → 89.3 → 90.8) with a linear trend slope of only +0.77 pts/section (R² ≈ 0.01). A one-way ANOVA shows section membership explains ~33% of grade variance (F(5, 134) ≈ 13.4, p < 0.001, η² ≈ 0.33).
- **Spread varies dramatically.** SD ranges from 7.2 (S1) to 25.1 (S4) — a ~12:1 variance ratio. Mean and SD are strongly inversely related (r ≈ −0.97): the low-mean sections are bimodal, not uniformly low. This points to assessment/grading inconsistency across sections rather than differing student ability.
- **Test sections outperformed control sections.** Test mean 92.0 vs. control mean 76.3 (~15.7-point gap), with far less variance in test (SD 9.8 vs. 21.2). Groups are unbalanced and not randomly assigned, so no causal claim is made.
- **SQL assignment completion is highly variable.** Median time to complete is ~5 days (F01) vs. ~2.6 days (F04X), ranging from under a day to over two weeks.
- **The built-in "low grade alert" column is unreliable** — it flags only 3 of 140 rows while missing the lowest grades — and was excluded from analysis.

Full details in the per-analysis write-ups below.

## Repository Structure

| Path | Description |
|---|---|
| `analysis.ipynb` | Six-section grade distribution analysis with visualizations (box/swarm, violin/KDE, trend, heteroscedasticity) |
| `analysis_02.md` | Written report: grade analysis across the 6 sections (summary stats, ANOVA, caveats, recommendations) |
| `grade_analysis.ipynb` | Control vs. test section grade comparison |
| `grade_analysis_report.md` / `.pdf` / `.docx` | Written report of the control-vs-test comparison |
| `grade_comparison.png` | Boxplot + KDE histogram of Ctrl vs. Test grades |
| `test_results_analysis.ipynb` | SQL assignment time-to-complete analysis |
| `test_result_analysis.md` | Written report on time-to-complete findings |
| `days_to_complete.png` | Histogram of days to complete the SQL assignment |
| `visualization_plan.md` | Planned notebook visualizations mapped to specific findings |
| `Sect_*_cleaned.csv` | Per-section grade data (Overall Grade, alerts, missed due dates, hours in course) |
| `CIS_120A_*_sql_assignment_cleaned.csv` | SQL assignment submission timestamps and grades |
| `main.py`, `pyproject.toml` | Project scaffold and dependencies (Python ≥ 3.12) |

## Getting Started

Requirements: Python 3.12+ and [uv](https://docs.astral.sh/uv/).

```bash
# Install dependencies and create the virtual environment
uv sync

# Launch Jupyter or run a notebook
uv run jupyter lab
# or execute notebooks headlessly
uv run nbclient analysis.ipynb
```

## Methodology Notes

- Data are observational; all CSVs are `*_cleaned.csv` exports of LMS records.
- Sections are treated as independent cohorts (different students), not repeated measures.
- Every section is left-skewed (mean < median), so medians and IQRs are reported alongside means.
- The unreliable `Overall Grade Alert` column was excluded; see caveats in `analysis_02.md` §5.

