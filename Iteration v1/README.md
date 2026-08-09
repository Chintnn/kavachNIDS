# README — v1: Supervised-Only Baseline

**File:** `ML_Bubble_2026_Defense_IDS_v1.ipynb`
**ML Bubble 2026 — Defense & National Security (India) | Track: TE/BE**

---

## What This Version Does

The foundational version of the project. Trains three **supervised** classifiers to detect network
intrusions using the NSL-KDD benchmark dataset, compares them on standard evaluation metrics, and
saves the best-performing model for deployment.

This version answers the core question: **can a machine learning model tell normal network traffic
apart from an attack, using only labeled historical examples?**

---

## Dataset

**NSL-KDD** — 125,973 training records, 22,544 test records, 41 network traffic features (duration,
byte counts, service type, error rates, etc.). We use the **official train/test split**, not a random
split — the official test set contains attack sub-types never seen in training, which is a more
realistic and harder evaluation than most tutorials use.

---

## Pipeline

1. **Data loading** — auto-downloads NSL-KDD train/test CSVs
2. **EDA** — class balance, attack category breakdown, correlation heatmap
3. **Preprocessing** — categorical encoding (protocol_type, service, flag), feature scaling
4. **Train/test split** — official NSL-KDD split (test set has unseen attack variants)
5. **Three models trained:** Logistic Regression, Random Forest, XGBoost
6. **Comparative evaluation** — accuracy, precision, recall, F1, ROC-AUC, confusion matrices, ROC curves
7. **Feature importance** — which network features matter most (XGBoost)
8. **Bonus: multi-class classification** — identifying DoS / Probe / R2L / U2R attack categories, not
   just binary normal/attack
9. **Model saving** — persists model + preprocessing objects via `joblib`

---

## Results

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---|---|---|---|---|
| **XGBoost** | **0.8012** | **0.9684** | **0.6727** | **0.7939** | **0.9700** |
| Random Forest | 0.7741 | 0.9669 | 0.6245 | 0.7589 | 0.9645 |
| Logistic Regression | 0.7539 | 0.9253 | 0.6176 | 0.7408 | 0.8714 |

*(Precision/Recall/F1 are for the **attack** class — correctly detecting actual intrusions.)*

**XGBoost is the best single model**, with very high precision (97%) but moderate recall (67%) — when
it flags something as an attack, it's almost always right, but it misses about a third of real attacks
on this hard, distribution-shifted test set.

### Multi-Class Attack Detection (Bonus Section)

| Category | Precision | Recall | F1-Score |
|---|---|---|---|
| DoS | 0.96 | 0.82 | 0.88 |
| Probe | 0.86 | 0.72 | 0.78 |
| R2L | 0.99 | 0.06 | 0.11 |
| U2R | 0.79 | 0.16 | 0.27 |
| normal | 0.67 | 0.97 | 0.79 |

**Notable finding:** R2L and U2R attacks are detected very poorly (6% and 16% recall) despite high
precision. These attack types are rare in the training data and the test set includes variants never
seen in training — a realistic and important limitation to be upfront about, not hide.

---

## Key Design Decisions

- **Official train/test split, not random** — avoids the common mistake of reporting inflated accuracy
  from data leakage; forces the model to generalize to genuinely unseen attack variants.
- **Three algorithm families compared** — shows the trade-off between interpretability (Logistic
  Regression) and predictive power (XGBoost), rather than jumping straight to the "best" one.
- **Explicit label encoding** — `attack=1, normal=0`, so all precision/recall/F1 metrics (which default
  to scoring class 1) correctly measure *attack* detection, not normal-traffic detection. *(This was a
  bug in an earlier draft of this notebook — see the comprehensive README for details — and has been
  fixed in this version.)*

---

## Limitations of This Version

- Uses **default/hand-picked hyperparameters** — no systematic tuning (addressed in v3)
- **No unsupervised learning** — can't catch attack types with zero labeled examples (addressed in v2)
- **Single train/test split evaluation** — no cross-validation to check result stability (addressed in v3)
- **No feature selection** — uses all 41 features even though several are likely redundant (addressed in v3)
- **Single-model deployment** — no ensembling of multiple models (addressed in v4)
- **Fixed 0.5 decision threshold** — doesn't account for the fact that missing an attack is worse than
  a false alarm (addressed in v4)

---

## When to Use This Version

Use v1 if you need the **simplest, fastest-to-explain** submission — good for the SE track, or as a
first pass before layering on the more advanced techniques in v2–v5. It's also the fastest notebook to
run (~2 minutes end-to-end).
