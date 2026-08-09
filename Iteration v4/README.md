# README — v4: Ensembling, Cost-Sensitive Thresholds & More Unsupervised Methods

**File:** `ML_Bubble_2026_Defense_IDS_v4.ipynb`
**Builds on:** v3
**ML Bubble 2026 — Defense & National Security (India) | Track: TE/BE**

---

## What This Version Adds

Three new sections, moving from "does the model work" toward "is this how you'd actually run it in
production":

- **Section 16 — Ensemble & Stacking:** combines Logistic Regression, Random Forest, and XGBoost via a
  Voting Classifier and a Stacking Classifier, rather than picking a single winner
- **Section 17 — Threshold Tuning:** replaces the default 0.5 decision threshold with one chosen by an
  explicit cost function, where missing an attack is weighted 5x worse than a false alarm
- **Section 18 — More Unsupervised Methods:** adds One-Class SVM, Local Outlier Factor, and DBSCAN
  alongside v2's Isolation Forest and K-Means

---

## New Results

### Ensemble & Stacking (Section 16)

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---|---|---|---|---|
| **XGBoost (tuned, best single model)** | 0.7883 | 0.9672 | 0.6502 | **0.7776** | **0.9721** |
| Stacking Classifier | 0.7873 | 0.9673 | 0.6483 | 0.7763 | 0.9613 |
| Voting Classifier | 0.7776 | 0.9668 | 0.6310 | 0.7636 | 0.9549 |

**Honest finding:** neither ensemble beat the single tuned XGBoost model on this dataset. This is a
legitimate result, not a failed experiment — it means XGBoost was already capturing most of the
learnable signal in the data, so the added complexity of ensembling wasn't earning its keep here. The
single best model was carried forward for threshold tuning.

### Threshold Tuning (Section 17) — the standout result of this version

| Threshold | Precision | Recall | F1-Score |
|---|---|---|---|
| 0.50 (default) | 0.9672 | 0.6502 | 0.7776 |
| **0.05 (cost-optimal)** | **0.9676** | **0.7485** | **0.8441** |

Using a cost function that weights a missed attack **5x** worse than a false alarm, the optimal
threshold dropped all the way to **0.05** — the model becomes far more willing to flag borderline
traffic as an attack. This produced:
- **Recall jumped from 65% to 75%** — catching substantially more real attacks
- **Precision stayed essentially unchanged** (96.7% → 96.8%) — the extra attack flags were mostly correct
- **27.6% reduction in total operational cost** compared to the default threshold

**This is the single biggest improvement in the entire project (v1–v5)** — bigger than tuning,
ensembling, or feature selection — and it came from a decision most tutorials skip entirely: actually
defining what "good" means for your specific deployment, instead of accepting scikit-learn's default.

### More Unsupervised Methods (Section 18)

| Method | Precision | Recall | F1-Score | Notes |
|---|---|---|---|---|
| Isolation Forest (full test set) | 0.834 | 0.804 | 0.819 | Scales to full dataset |
| One-Class SVM (subsampled) | 0.770 | 0.944 | **0.848** | Strong recall, poor scalability |
| Local Outlier Factor (subsampled) | 0.723 | 0.945 | 0.819 | Good at local/density anomalies |

One-Class SVM had the highest recall and F1 of any unsupervised method tested (on a 5,000-row
subsample, due to its poor scalability to the full dataset).

**DBSCAN** (exploratory only, no labels used): found **17 natural clusters** in the attack traffic and
flagged **3.3% of points as noise/outliers** — unlike K-Means, it wasn't told to find exactly 4
clusters, and its noise category is itself informative for flagging unusual traffic.

---

## Key Design Decisions

- **Cost ratio (5:1 for FN:FP) is illustrative, not universal** — a real deployment would set this
  based on actual incident-response cost data from the organization, not a fixed assumption.
- **DBSCAN deliberately excluded from the deployable model artifacts** — it has no native way to score
  new, unseen points (no `predict()` method), so unlike the other four unsupervised methods, it isn't a
  deployable classifier, just an exploratory tool.
- **One-Class SVM and LOF trained/evaluated on subsamples**, disclosed explicitly — SVM-based methods
  scale roughly quadratically and aren't tractable on the full 126K-row training set without further
  optimization (e.g. `SGDOneClassSVM`).

---

## Trade-offs vs. v3

| | v3 | v4 (+ ensemble, threshold, more unsupervised) |
|---|---|---|
| Deployment realism | Good (tuned single model) | **Much better** — cost-aware decision-making |
| Best F1-score | 0.804 (feature-selected XGBoost) | **0.844** (threshold-tuned XGBoost) |
| Unsupervised methods available | 2 (Isolation Forest, K-Means) | 5 (+ One-Class SVM, LOF, DBSCAN) |
| Ensembling attempted | No | Yes (didn't beat single model, but now demonstrated + explained) |
| Notebook runtime | ~5 min | **~9 min** (Stacking Classifier's internal CV and SVM-based methods add real cost) |
| Conceptual complexity | Moderate | **High** — more to explain in a viva, but each piece has a clear "why" |

**This is a genuine upgrade in deployment sophistication, with two trade-offs:** runtime (nearly double
v3), and a slightly harder story to tell (ensembling "didn't work" needs framing as a legitimate
finding, not a failure — see the note above).

---

## Limitations Carried Over / New to v4

- Ensembling and unsupervised methods still largely run as **separate, parallel systems** rather than
  feeding into each other (addressed in v5's hybrid approach)
- The 5:1 cost ratio is a stated assumption, not derived from real incident data — worth flagging as a
  limitation in any presentation
- One-Class SVM/LOF results are based on a 5,000-row subsample and may not perfectly represent
  full-dataset performance

---

## When to Use This Version

Use v4 if the presentation/evaluation criteria reward **deployment-mindedness** — this is the version
that best answers "how would you actually run this system," not just "does the model work." The
threshold-tuning result (Section 17) is the strongest single talking point in the whole project.
