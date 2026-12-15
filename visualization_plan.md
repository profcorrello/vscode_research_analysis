# Visualization Plan — `analysis.ipynb`

This plan turns the findings in `analysis_02.md` into a sequence of notebook cells. All plots use **seaborn** on top of the `all_sections` DataFrame (six sections combined, with a `Section` column and columns: `Overall Grade`, `Overall Grade Alert`, `Missed Due Dates`, `Missed Due Dates Alert`, `Hours in Course`).

## Prerequisite setup (already in the notebook)

- `import pandas as pd`, `import seaborn as sns`, `import matplotlib.pyplot as plt`
- `sns.set_theme(style="whitegrid")`
- `SECTION_FILES` dict maps the six CSV files to the **S1–S6 labels used in `analysis_02.md`**. Note: mapping is by grade distribution, **not** filename order — the md's S1 (mean 93.35, n=20) is actually `CIS_120_F04X_2026_cleaned.csv`, and the two failing sections (md S2/S4) are `W02X` and `W05`. This mismatch must stay visible in any narrative that mentions chronological order.
- `all_sections = pd.concat(dfs.values(), ignore_index=True)`

---

## Planned notebook cells (in order)

### Cell 1 — Distribution of Overall Grade by Section (the core plot)

**Finding it supports:** §2–§4 — S2/S4 collapse with huge dispersion; S1/S5/S6 are tight and high; every section is left-skewed.

**Plot:** `sns.boxplot(data=all_sections, x="Section", y="Overall Grade", hue="Section", palette=..., order=["S1","S2","S3","S4","S5","S6"])` layered with `sns.swarmplot(..., color="black", size=3)` (or `boxenplot` for a more detailed distribution shape given small n).

**Why:** Shows mean/median spread, the 3.5× SD difference, and the bimodal low tail of S2/S4 in one view. Overlaying individual points matters because n is small (19–26 per section) — boxplots alone hide the bimodality.

### Cell 2 — Mean ± SD summary bar / point plot

**Finding it supports:** §2 — means run 93.4 → 69.7 → 80.1 → 61.0 → 89.3 → 90.8 (zig-zag, no trend).

**Plot:** `sns.barplot` (or `sns.pointplot`) of `Overall Grade` by `Section` with the errorbar set to standard deviation, plus a median marker (`sns.catplot(kind="bar")` or manual `ax.scatter` for medians since every section has mean < median).

**Why:** Makes the "zig-zag not trend" point visually obvious; adding the median shows the left skew (§3).

### Cell 3 — Least-squares trend line over section means

**Finding it supports:** §2 — slope +0.77 pts/section, R² ≈ 0.01.

**Plot:** Compute per-section means, fit `np.polyfit` (or seaborn's `regplot` / `lmplot` on the means), overlay the fitted line on the section-mean points. Annotate slope and R².

**Why:** Directly refutes the "improving over time" reading and quantifies it.

### Cell 4 — Mean vs. dispersion (the heteroscedasticity plot)

**Finding it supports:** §3 — SD ranges 7.21 → 25.05; mean–SD correlation r ≈ −0.97; IQR ranges 6×.

**Plot:** A two-panel figure (subplots): (a) SD per section as a bar/point chart; (b) scatter of section mean (x) vs. SD (y), points labeled S1–S6 with `sns.regplot` trend line. Optionally an IQR bar next to SD.

**Why:** The inverse mean–spread relationship (low-mean sections are bimodal, not uniformly low) is the headline structural finding and is hard to see in a table.

### Cell 5 — Violin / KDE by section

**Finding it supports:** §3 — all six sections left-skewed; S2/S4 bimodal-looking; §4 — ceiling compression in S1/S5/S6 (54–78% scoring ≥ 90) vs. S3/S4 nobody above 93.4.

**Plot:** `sns.violinplot(data=all_sections, x="Section", y="Overall Grade", inner=None)` over a `sns.stripplot`, or `sns.displot` faceted KDE grid (`kind="kde", col="Section"`). Add a horizontal reference line at y=90 to show the ceiling compression.

**Why:** Violins expose the bimodality of S2/S4 and the ceiling pile-up at 99+ that boxplots compress away. The y=90 line makes §4's ceiling argument visible.

### Cell 6 — Missed Due Dates vs. grade (early-warning signal)

**Finding it supports:** §6 — missed-due-dates averages differ across sections; the two failing sections have the most missed work, but S1 is a counterexample.

**Plot:** `sns.scatterplot(data=all_sections, x="Missed Due Dates", y="Overall Grade", hue="Section")` with `sns.regplot` trend line per the pooled data.

**Why:** Tests the "missed deadlines as an early-warning trigger" recommendation, and honestly shows S1 as the counterexample (highest missed dates, highest grade).

### Cell 7 — Hours in Course by section

**Finding it supports:** §1/§5 — cohort comparison context (engagement proxy once metadata exists).

**Plot:** `sns.boxplot`/`sns.violinplot` of `Hours in Course` by `Section`, ordered S1–S6.

**Why:** Cheap context plot; if engagement differs by section it strengthens the "sections are not equivalent" claim in §4/§5.

### Cell 8 (optional) — Alert-flag audit

**Finding it supports:** §5 caveat 3 — the `Overall Grade Alert` column is unreliable (flags 3 of 140 rows; misses S4's 14.75 and S2's 24.73).

**Plot:** `sns.countplot(x="Section", hue="Overall Grade Alert")` or a small stacked bar, showing flagged vs. unflagged counts against the known-low grades.

**Why:** Documents why the alert column was excluded from the analysis — good for reproducibility.

---

## Conventions for all cells

- **Section order:** always `order=["S1","S2","S3","S4","S5","S6"]` (matches md labels; *not* alphabetical filename order — see prerequisite note).
- **Palette:** use a fixed seaborn palette with the same color per section across all plots (define once, e.g. `SECTION_ORDER` / explicit `hue` order) so the reader can track S2/S4 vs. S1/S5/S6.
- **Figure size:** ~`(10, 5)` for per-section plots; `(12, 5)` for the two-panel Cell 4.
- **Every plot gets:** a title naming the finding it supports (referencing the § in `analysis_02.md`) and no chartjunk.
- **Skew note:** since mean < median in all six sections, plots should prefer showing median/IQR alongside the mean (md recommendation §6.4).