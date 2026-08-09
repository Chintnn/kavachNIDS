# README — v3: Rigorous Model Improvement

**File:** `ML_Bubble_2026_Defense_IDS_v3.ipynb`
**Builds on:** v2
**ML Bubble 2026 — Defense & National Security (India) | Track: TE/BE**

---

## What This Version Adds

v1 and v2 reported a single number from a single train/test split, using default or hand-picked model
settings. v3 adds three sections that make the evaluation genuinely rigorous — the single biggest gap
identified when reviewing v1/v2:

- **Section 13 — Cross-Validation:** 5-fold stratified CV on the training set, reporting mean ± std
  for each model, instead of one potentially lucky/unlucky number
- **Section 14 — Hyperparameter Tuning:** `RandomizedSearchCV` for Random Forest and XGBoost, searched
  on a 30,000-row subsample for tractability, then retrained on the full training set
- **Section 15 — Feature Selection:** reduces from 41 → 20 features using XGBoost's feature importance
  ranking, and checks whether the simpler model holds up

---

## New Results

### Cross-Validation (Section 13) — on training-distribution data

| Model | Accuracy (mean ± std) | F1-Score (mean ± std) |
|---|---|---|
| Logistic Regression | 0.9538 ± 0.0022 | 0.9499 ± 0.0025 |
| Random Forest | 0.9989 ± 0.0002 | 0.9988 ± 0.0002 |
| XGBoost | 0.9992 ± 0.0002 | 0.9991 ± 0.0002 |

**Important finding:** these CV scores (~0.95–0.999 F1) are dramatically higher than the ~0.74–0.79 F1
seen on the actual held-out NSL-KDD test set in v1. This isn't a contradiction — it's the clearest
possible illustration of **why the official train/test split matters**. Cross-validation measures
performance on data from the *same distribution* as training; the official test set deliberately
includes attack types the model has never seen. The huge gap between these numbers is itself a result
worth discussing in a presentation.

### Hyperparameter Tuning (Section 14)

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|
| Random Forest (default) | 0.7741 | 0.9669 | 0.6245 | 0.7589 |
| Random Forest (tuned) | 0.7787 | 0.9679 | 0.6322 | 0.7648 |
| XGBoost (default) | **0.8012** | 0.9684 | **0.6727** | **0.7939** |
| XGBoost (tuned) | 0.7883 | 0.9672 | 0.6502 | 0.7776 |

**Honest, counter-intuitive finding:** tuned XGBoost actually scored *lower* on the held-out test set
than the default configuration. This happens because RandomizedSearchCV optimizes for performance on
the training distribution (via CV), but the official test set has a deliberate distribution shift. This
is a legitimate and defensible result — it demonstrates deep understanding of the dataset design to
report and explain, rather than a failure to hide.

Random Forest, in contrast, did improve modestly with tuning (F1: 0.759 → 0.765).

### Feature Selection (Section 15)

| Model | Accuracy | F1-Score | ROC-AUC |
|---|---|---|---|
| XGBoost (tuned, all 41 features) | 0.7883 | 0.7776 | 0.9721 |
| **XGBoost (tuned, top 20 features)** | **0.8095** | **0.8040** | 0.9683 |

**Feature selection improved performance** — cutting from 41 to 20 features actually raised F1 from
0.778 to 0.804. This suggests the "long tail" of minor features was adding noise rather than signal,
and a leaner model generalizes better to the shifted test distribution. This is also operationally
valuable: fewer fields to collect and validate per network connection in a real-time pipeline.

Top selected features included: `src_bytes`, `count`, `dst_bytes`, `protocol_type`, `hot`,
`dst_host_same_src_port_rate`, `dst_host_srv_count`, `same_srv_rate`, and 13 others.

---

## Key Design Decisions

- **RandomizedSearchCV over GridSearchCV** — an exhaustive grid over even a modest parameter space is
  too expensive on 100K+ rows; random sampling gets most of the benefit at a fraction of the cost.
- **Search on a subsample, retrain on full data** — the hyperparameter search itself runs on 30,000
  rows for speed, but the final chosen configuration is retrained on the complete ~126K-row training
  set before evaluation, so the deployed model isn't undertrained.
- **Feature selection based on the tuned model's importances**, not the original default model — keeps
  the pipeline internally consistent.

---

## Trade-offs vs. v2

| | v2 | v3 (+ rigor) |
|---|---|---|
| Evaluation rigor | Single split | 5-fold CV + single split |
| Model configuration | Default/hand-picked | Systematically searched |
| Feature count | 41 (all) | 20 (selected) — and it's *better*, not just faster |
| Best supervised F1 | 0.794 (default XGBoost) | **0.804** (tuned XGBoost, top-20 features) |
| Notebook runtime | ~3 min | **~5 min** (CV + search add real compute cost) |
| Defensibility in a viva | Good | **Much stronger** — "we searched systematically" beats "we picked round numbers" |

**This is a genuine upgrade, with one real trade-off: runtime.** The hyperparameter search and 5-fold
CV meaningfully increase notebook execution time. For a live demo under time pressure, that's worth
planning around (e.g., running the notebook in advance and presenting saved outputs).

---

## Limitations Carried Over / New to v3

- Best single model is still evaluated **alone** — no ensembling of the three algorithms (addressed in v4)
- Still uses the arbitrary 0.5 decision threshold (addressed in v4)
- Tuning search space, while reasonable, is not exhaustive — a larger `n_iter` or full grid search could
  find better configurations at the cost of more runtime
- The counter-intuitive "tuning made it worse" result for XGBoost is dataset-specific to NSL-KDD's
  engineered distribution shift; it should not be read as "tuning doesn't help in general"

---

## When to Use This Version

Use v3 when evaluation rigor matters more than the deployment sophistication of v4/v5 — e.g., for a
report or paper-style submission where a reviewer will scrutinize the methodology, or to directly
demonstrate understanding of cross-validation and hyperparameter search as distinct ML concepts.
