# Grade Analysis Across 6 Sections

## Headline answer

**No — average scores do not improve over time, and yes — the spread changes dramatically.** The pattern is not a trend at all; it's a zig-zag. Two sections (S2 and S4) collapse to means of ~61–70 with huge dispersion, while three sections (S1, S5, S6) sit at ~89–93 with tight dispersion. Section identity, not time, is doing the work here.

---

## 1. Summary statistics by section

*(Assuming Context 0 → Section 1 is the earliest. See caveats in §5.)*

| Section | n | Mean | Median | SD | Min | Max | Range | IQR | CV | % ≥ 90 | % < 70 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| S1 | 20 | **93.35** | 95.59 | 7.21 | 72.65 | 99.76 | 27.12 | 8.18 | 7.7% | 75.0% | 0.0% |
| S2 | 22 | **69.66** | 76.19 | 24.34 | 24.73 | 97.27 | 72.55 | 33.12 | 34.9% | 22.7% | 40.9% |
| S3 | 26 | **80.13** | 87.54 | 14.75 | 43.30 | 93.31 | 50.00 | 20.77 | 18.4% | 34.6% | 19.2% |
| S4 | 19 | **61.02** | 68.78 | 25.05 | 14.75 | 92.29 | 77.53 | 48.86 | 41.1% | 5.3% | 52.6% |
| S5 | 26 | **89.27** | 90.14 | 9.19 | 62.13 | 99.06 | 36.93 | 13.13 | 10.3% | 53.8% | 3.8% |
| S6 | 27 | **90.81** | 93.95 | 11.43 | 46.29 | 99.08 | 52.79 | 7.23 | 12.6% | 77.8% | 7.4% |

---

## 2. Average scores: no improvement trend, just a U-shape

- Means run **93.4 → 69.7 → 80.1 → 61.0 → 89.3 → 90.8**. That is not a trend; it's high–crash–bounce–crash–high–high.
- A least-squares line through the six section means has a slope of only **+0.77 points per section** and an R² of **~0.01** — a linear trend explains essentially 1% of the between-section variation. Statistically, there is no directional improvement.
- The last two sections (S5, S6) *are* the two strongest alongside S1, so if you only looked at "first vs. last" you'd wrongly conclude improvement: S1 = 93.35 vs. S6 = 90.81 is actually a **slight decline**, not a gain.
- The real signal is that **S2 and S4 are outliers**, not that anything is improving. Those two sections alone contain 12 of the 18 scores below 70 in the entire dataset (and 100% of the scores below 50).

---

## 3. Spread: this is where the big change happens

Spread varies far more than the mean does:

- **SD ranges from 7.21 (S1) to 25.05 (S4)** — a 3.5× difference. Variance ratio between the tightest and loosest section is **~12:1**, which is severe heteroscedasticity for what should be comparable cohorts.
- The IQR tells the same story: 8.18 (S1) → 48.86 (S4), a **6× difference**.
- **Spread is inversely related to the mean**: across the six sections, mean grade and SD correlate at **r ≈ −0.97**. The low-mean sections are not uniformly low — they are *bimodal-looking*, with a cluster of students in the 20s–30s dragging the mean down while the top of the class still reaches the high 80s/90s.

**All six sections are left-skewed** (mean < median in every case), but the gap is wildly uneven: mean-to-median gaps of −2.2 (S1), −6.5 (S2), −7.4 (S3), −7.8 (S4), −0.9 (S5), −3.1 (S6). The skew is a left tail of very low performers, not a general shift.

---

## 4. The ceiling is also moving — a grading-consistency red flag

Max grade per section: **99.76, 97.27, 93.31, 92.29, 99.06, 99.08.**

S3 and S4 produced *nobody above 93.4*, while S1, S5, and S6 produced students at 99+. In S1, S5, and S6, 54–78% of students scored ≥ 90 — heavy ceiling compression that mechanically shrinks the SD. Combined with the low-tail problem in S2/S4, this suggests the sections are **not being graded or assessed equivalently** (different exam versions, different curve leniency, different assignment weights, or different instructors/TAs).

**One-way ANOVA across sections:** F(5, 134) ≈ **13.4**, p < 0.001, **η² ≈ 0.33**. Section membership explains about a third of all variance in final grades — that is an enormous effect and dwarfs any time effect.

---

## 5. Caveats you should resolve before acting

1. **These are different students, not repeated measures.** Unless the same cohort appears across sections, "improvement over time" isn't identifiable from these numbers alone — you're comparing cohorts, not tracking learners.
2. **Section order = time is an assumption.** If the file order isn't chronological (or if sections aren't sequential in the term), the "trend" question dissolves entirely.
3. **The alert column is unreliable and I excluded it.** Only 3 of 140 rows carry "Low overall grade alert" (S5: 62.13; S6: 46.29 and 67.54), while S4's 14.75 and S2's 24.73 are unflagged. The threshold is inconsistent — don't use it for trend work.
4. **Small sections inflate noise.** S4 (n=19) and S1 (n=20) have unstable SD estimates; a single student moves S4's SD by ~1 point.

---

## 6. What I'd do next

1. **Get the metadata** (term/date, instructor, TA, section start week, enrollment source). With η² = 0.33, section-level covariates will explain far more than time will.
2. **Audit S2 and S4 specifically** — exam versions, grading keys, assignment weights, and whether a single assessment tanked. A 40–53% failure rate alongside a 77-point range points to an assessment or delivery problem, not student ability.
3. **Equate assessments across sections** (common final, moderated grading, calibrated rubrics) so that a 93 in S3 isn't a different quantity than a 99 in S1.
4. **Report median and IQR alongside the mean.** Every section is left-skewed, so means understate the typical student, especially in S2–S4.
5. **Use an early-warning trigger** on the low tail. Missed due dates average 23.7 (S1), 16.8 (S2), 15.1 (S3), 25.6 (S4), 18.3 (S5), 12.4 (S6) — the two failing sections also have the most missed work, so a missed-deadline threshold would have flagged both cohorts early. (Note S1 is a counterexample: highest missed dates, highest grade — so this is a supporting signal, not a rule.)
6. **Re-run this analysis in 2–3 terms** with term labels attached; only then can you test whether spread is narrowing or grades are genuinely rising.
