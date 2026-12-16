# Action Research Project Results Summary (Revised)

## Project Metadata
* **Institution:** Muskegon Community College (MCC)
* **Faculty Member:** Clayton Corrello
* **Department:** Business
* **Discipline:** Computer Literacy
* **Course:** CIS-120A
* **Project Title:** Learning Database Essentials with Structured Query Language (SQL)

---

## 1. Research Question & Objective
* **Research Question:** How does the implementation of asynchronous, self-directed workbooks compare to traditional instructor-led demonstrations in achieving student mastery of SQL CRUD operations in CIS-120A?
* **Institutional Rationale:** To improve institutional assessment, enhance student success, and increase instructor effectiveness during the third year of probation by examining course data, implementing a pedagogical change, and evaluating the quantitative outcomes.

---

## 2. Background & Multi-Perspective Rationale
* **Student Perspective:** CIS-120A covers foundational technology and Office 365, alongside basic relational database concepts (Oracle, SQL Server). Database mastery is a prerequisite for the Data Science Certificate path and advanced Computer Science courses. An independent, asynchronous module provides necessary scheduling flexibility for students.
* **Colleague Perspective:** While a 1-credit Basic SQL course exists, it lacks schedule flexibility for students with work or family commitments. Modularizing this content gives academic advisors and counselors more flexible pathways for students and serves as a potential model for other technical skills at MCC.
* **Expert Perspective:** Hiring managers and job placement experts emphasize that foundational database skills significantly enhance employability and career growth in Business and Computer Science fields.
* **Self Perspective:** Drawing on nearly four decades of experience as a software engineer, database technology is a foundational skill for business, tech-adjacent fields, and understanding modern AI.

---

## 3. Student Learning Outcomes (SLOs) & Performance Indicators

### Student Learning Outcomes
1. Understand how relational databases function and demonstrate the ability to create, update, delete, and manipulate tables (CRUD operations).
2. Understand table relationships and extract information across multiple tables using SQL queries.
3. Understand how relational databases extend beyond Excel tables and demonstrate how to export query results for use in other tools (e.g., Office 365).

### Performance Indicators
* Manage database connections using a database visualization tool.
* Create tables from scratch, import data into new tables, and configure appropriate data types and indexes.
* Analyze specific data problems, execute queries across one or more tables to solve them, and export the extracted data.
* Read and analyze existing SQL statements to determine their functionality and expected execution outcomes.

---

## 4. Methodology & Instructional Intervention
* **Instructional Delivery:** Transition from traditional instructor-led demonstrations to an asynchronous, self-directed workbook format featuring recorded lectures and demonstrations.
* **Hands-On Practice:** Provide students with access to industry-standard database visualization tools and pre-built datasets in an online environment.
* **Scaffolded Feedback:** Implement short, sequential tasks that mimic real-world data workflows and provide automated, immediate feedback.

---

## 5. Assessment Plan & Quantitative Metrics
* **Grading Structure:** Students complete frequent, short quizzes following practice sessions with unlimited opportunities to resubmit for mastery. Earning all required "badges of completion" fulfills the module (graded as Complete/Incomplete to award points toward the CIS-120A final grade).
* **Quantitative Metrics Collected:**
  * Overall Grade distributions for control (Ctrl) sections versus test (asynchronous workbook) sections across 2026 terms.
  * Time-to-complete (days from first opening the SQL assignment to last attempt submission) for graded submissions.
  * Attempt counts and submission behavior for the SQL assignment tasks.
* **Data Sources:** Six cleaned course grade datasets (4 control sections, n = 93; 2 test sections, n = 48) and two SQL assignment datasets (F01 and F04X test sections), analyzed in `grade_analysis.ipynb` and `test_results_analysis.ipynb`.

---

## 6. Project Results

### Overall Grade Comparison (Ctrl vs Test)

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

* **Test sections scored substantially higher.** The test group mean (92.03) is ~15.7 points above the control mean (76.30); the median difference is ~11.6 points.
* **Test sections show much less variance.** Std dev is 9.79 for test vs 21.23 for control; the control group's minimum grade (14.75) is dramatically lower than the test group's minimum (46.29).
* **Distributions differ in shape.** The control distribution is wide and spread across the full grade range, while the test distribution is heavily concentrated at the high end.

![Overall Grade: Ctrl vs Test](grade_comparison.png)

### SQL Assignment Time-to-Complete (Graded Submissions, Grade > 0)

| Assignment | n | Mean | Std | Min | 25% | Median | 75% | Max |
|------------|---|------|-----|-----|-----|--------|-----|-----|
| F01  | 15 | 4.92 | 4.19 | 0.006 | 1.54 | 4.97 | 7.97 | 14.27 |
| F04X | 6  | 3.86 | 4.28 | 0.015 | 0.55 | 2.64 | 6.03 | 10.86 |

* **Wide variability:** Completion times range from under one day to over two weeks, with large standard deviations relative to the means — student behavior is highly dispersed.
* **F04X is completed somewhat faster:** The median time to complete F04X (2.64 days) is roughly half that of F01 (4.97 days), though based on a smaller sample (n = 6 vs. n = 15) and interpreted with caution.
* **Many quick completions, some long tails:** The quartile spread is large for both assignments, indicating a mix of students completing the assignment within a day and students waiting over a week.

![Time to Complete Assignment](days_to_complete.png)

---

## 7. Interpretation of Results
* The asynchronous, self-directed workbook sections consistently outperformed the control sections on overall grade, with both a higher central tendency (~15.7-point mean advantage) and far less spread (std dev 9.79 vs 21.23).
* The compressed, elevated distribution of test-section grades suggests the workbook format may be particularly effective at supporting lower-performing students who historically dragged down the control distribution (control minimum 14.75 vs test minimum 46.29).
* Time-to-complete data indicates students are engaging with the SQL assignment on their own schedules, with a wide dispersion of completion times consistent with the intended asynchronous flexibility.
* **Caveats:** The groups are unbalanced (93 vs 48 students), sections were not randomly assigned, and this is observational data — the difference cannot be attributed causally to the intervention without further analysis (e.g., a Mann-Whitney U or t-test).

---

## 8. Reflective Critique
* **What worked well:** The test sections' higher and tighter grade distribution suggests the asynchronous workbook format supported mastery learning through unlimited resubmissions and immediate automated feedback.
* **Challenges encountered:** Wide variability in completion times (from under a day to over two weeks) indicates some students delay engagement with the material; small sample sizes for some test sections (e.g., n = 6 for the F04X time analysis) limit statistical reliability.
* **Recommended adjustments:** Track engagement timing to identify and nudge delayed students; collect significance testing on the control/test difference; continue unlimited resubmission as a mastery mechanism.

---

## 9. Plans for Dissemination
* Share findings with the MCC evaluation team, department chair, and dean as part of the third-year probation documentation.
* Present results to the Business and Computer Literacy departments as a model for modularizing other technical skills content into asynchronous, self-directed workbooks.
* Offer the workbook format as a flexible pathway for academic advisors and counselors when placing students with work or family commitments.
* A video summary will be made available on the author's YouTube channel.
* All research material will be available on Github. NOTE: All student identifiable data has been scrubbed from the code and data files.
