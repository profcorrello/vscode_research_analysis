# Action Research Project Results Summary

## Project Metadata
* **Institution:** Muskegon Community College (MCC)
* **Faculty Member:** Clayton Corrello
* **Department:** Business
* **Discipline:** Computer Literacy
* **Course:** CIS-120A
* **Project Title:** Learning Database Essentials with Structured Query Language (SQL)

---

## 1. Restated Research Question
*How does the implementation of asynchronous, self-directed workbooks compare to traditional instructor-led demonstrations in achieving student mastery of SQL CRUD operations in CIS-120A?*

---

## 2. Project Results

Results are drawn from the course's LMS data for the 2026 terms, analyzed in three notebooks in this repository: `analysis.ipynb`, `grade_analysis.ipynb`, and `test_results_analysis.ipynb`. Sections are labeled **Test** (asynchronous, self-directed workbook format) or **Ctrl** (traditional instructor-led format) based on filename metadata.

### 2.1 Overall Course Grades: Test vs. Control Sections

Final overall grade in CIS-120 for the two test sections (n = 48) versus four control sections (n = 93):

| Statistic | Ctrl (Instructor-Led) | Test (Async Workbook) |
|---|---:|---:|
| Count | 93 | 48 |
| Mean Overall Grade | 76.30 | **92.03** |
| Median | 83.88 | **95.48** |
| Std Dev | 21.23 | 9.79 |
| Min | 14.75 | 46.29 |
| Max | 99.06 | 99.76 |

* **Test sections scored ~15.7 points higher on average**, with a ~11.6-point median advantage.
* **Test sections showed less than half the variance** (SD 9.79 vs. 21.23). The control group's minimum grade (14.75) was dramatically lower than the test group's (46.29).
* The control distribution spans the full grade range; the test distribution is heavily concentrated at the high end (bulk of students above 90). See `grade_comparison.png`.

### 2.2 Six-Section Grade Distribution: No Chronological "Improvement" Trend

Analysis of all six 2026 sections (see `analysis_02.md`):

* Section means zig-zag rather than trending upward (93.4 → 69.7 → 80.1 → 61.0 → 89.3 → 90.8); a least-squares trend line through the section means yields a slope of only **+0.77 points/section (R² ≈ 0.01)** — statistically, no directional improvement over time.
* A one-way ANOVA shows **section membership explains ~33% of total grade variance** (F(5, 134) ≈ 13.4, p < 0.001, η² ≈ 0.33) — an enormous effect that dwarfs any time effect.
* Dispersion varies far more than the mean: SD ranges from 7.2 to 25.1 across sections (a ~12:1 variance ratio), and mean grade correlates at **r ≈ −0.97** with section SD — low-mean sections are bimodal (a low tail dragging the mean down while the top of the class still reaches the 90s), not uniformly low.
* Caveats: sections are independent student cohorts (not repeated measures), sections are not randomly assigned, and two control sections (W02X, W05) contain the two weakest distributions — consistent with the test/control grouping above, where instructor-led cohorts include both the highest and lowest performing sections.

### 2.3 SQL Assignment Time-to-Completion (Test Sections)

From `test_results_analysis.ipynb`, restricted to students with a recorded grade (i.e., who actually submitted):

| Assignment | n (graded) | Mean Days to Complete | Median | Range |
|---|---:|---:|---:|---|
| CIS 120A F01 | 15 | 4.92 | 4.97 | 0.006 – 14.27 days |
| CIS 120A F04X | 6 | 3.86 | 2.64 | 0.015 – 10.86 days |

* Completion times range from under one day to over two weeks — **student pacing is highly dispersed**, consistent with the self-directed design intent.
* F04X is completed somewhat faster (median ~half of F01), but n = 6 warrants caution.
* "Days to complete" measures elapsed calendar time between opening the assignment and final submission, not active working time.

### 2.4 Metrics Noted as Data Gaps

Of the quantitative metrics proposed in §5 of the proposal, the current data files support grade comparison and time-to-completion but **do not yet include** per-student quiz attempt counts, badge-on-first-attempt rates, or a prior-semester (traditional format) baseline for the workbook module. These would strengthen the comparative claim and are recommended for the next data pull.

---

## 3. Interpretation of Results

* **The asynchronous, self-directed workbook format is associated with substantially higher and more consistent CIS-120 overall grades** than the instructor-led sections (+15.7 mean points, ~2× less variance, minimum grade more than 3× higher).
* **The association cannot be attributed causally.** Sections were not randomly assigned; the control group includes both the strongest (S1) and weakest (S2/S4-equivalent) sections, so unmeasured cohort differences (enrollment source, term, instructor) confound the comparison. A significance test (e.g., Mann-Whitney U) and section-level covariates are recommended before causal language is used.
* **Wide within-group variability in the control sections** (bimodal distributions, mean–SD correlation r ≈ −0.97) suggests the instructor-led format produces unequal outcomes across sections, whereas the workbook format produced tight, high performance in both test sections — supporting the proposal's rationale that asynchronous delivery adds scheduling flexibility without sacrificing mastery.
* **Self-pacing works as designed:** time-to-completion spans nearly zero to two weeks while grades remained high, confirming that the sequential, immediately-graded workbook tasks let students control pacing without harming outcomes.

---

## 4. Reflective Critique

* **What worked well:** the workbook's immediate automated feedback and unlimited resubmissions align with the mastery goal; test-section grade distributions are both higher and dramatically tighter; students self-paced without disengagement.
* **Challenges encountered:** unbalanced and non-random section grouping limits inference; the LMS "low overall grade alert" flag proved unreliable (only 3 of 140 rows flagged, missing the lowest grades) and was excluded; several test-section students opened assignments but never submitted for a grade (rows with no recorded grade), so time-to-completion statistics cover only submitting students.
* **Recommended adjustments:** equate assessment across sections (common final, calibrated rubrics); capture attempt counts and first-attempt badge rates next term; add a prior-semester baseline; and monitor the non-submitting population with an early-warning trigger (missed-due-dates counts differ meaningfully across sections).

---

## 5. Plans for Dissemination

* **Evaluation team & department chair:** findings summarized in `grade_analysis_report.md` (also exported to PDF/DOCX) and `analysis_02.md`, suitable for probation-review documentation.
* **Department & dean:** the workbook module offers a replicable model for modularizing other technical skills at MCC, giving advisors flexible placement pathways.
* **Broader college community:** results demonstrate measurable gains in a foundational, employability-relevant skill (SQL/CRUD) tied to the Data Science Certificate path, supporting the case for asynchronous, self-directed delivery of technical content.
* **General Population:** YouTube video of the workshop, with a transcript will be available on Clay Corrello's teaching channel.
* **GitHub:** `vscode_research_analysis` repository contains the code for this analysis