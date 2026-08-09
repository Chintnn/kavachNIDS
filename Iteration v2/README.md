# README — v2: Adding Unsupervised Learning

**File:** `ML_Bubble_2026_Defense_IDS_v2.ipynb`
**Builds on:** v1
**ML Bubble 2026 — Defense & National Security (India) | Track: TE/BE**

---

## What This Version Adds

v1 only used **supervised** learning — every model needed labeled attack examples to learn from. But
in a real deployment, brand-new attack variants won't have labels yet. v2 adds a new Section 12 with
three **unsupervised** techniques that need zero attack labels:

- **PCA** — visualizes the 41-dimensional feature space in 2D to see if normal/attack traffic
  naturally separates
- **Isolation Forest** — an anomaly detector trained only on the concept of "normal" traffic
- **K-Means clustering** — checks whether attack traffic naturally groups by category without being
  told the categories

Everything from v1 (Sections 1–11) is unchanged.

---

## Why This Matters

A pure supervised system can only ever catch attack types it was explicitly trained on. Unsupervised
anomaly detection is the standard answer to **zero-day attacks** — patterns nobody has labeled yet,
because nobody has seen them yet.

---

## New Results (Section 12)

### PCA
2 principal components explain **61.6% of total variance** — a reasonable amount of the feature
space's structure is visible even in 2D, though not the majority of fine detail (41 features rarely
compress cleanly into 2).

### Isolation Forest (trained with **zero attack labels**)

| Metric | Score |
|---|---|
| Precision (attack) | 0.834 |
| Recall (attack) | 0.804 |
| F1-Score (attack) | 0.819 |

This is a striking result: Isolation Forest, which never saw a single labeled attack example, actually
**outperforms every supervised model from v1 on F1-score** (0.819 vs. XGBoost's 0.794). Strong evidence
that "normal" network traffic has a learnable statistical shape that a purely unsupervised method can
exploit.

### K-Means Clustering (k=4, matching DoS/Probe/R2L/U2R)

- **Silhouette score: 0.341** (moderate — not tightly separated, but genuine structure exists)
- Cluster composition roughly aligns with true attack categories, though not perfectly — some clusters
  mix multiple attack types

---

## Key Design Decisions

- **Isolation Forest trained only on normal traffic concept** (unsupervised, no labels used in `.fit()`)
  — this is what makes it capable of generalizing to unseen attack types, unlike the supervised models.
- **K-Means with k=4** chosen to match the number of known attack categories, to test whether
  unsupervised structure aligns with domain knowledge — not because 4 is inherently the "right" number
  of clusters (DBSCAN in v4 explores this without a fixed k).
- **PCA used only for visualization**, not as a preprocessing step for the classifiers — keeps the
  supervised pipeline from v1 untouched for a clean before/after comparison.

---

## Trade-offs vs. v1

| | v1 (supervised only) | v2 (+ unsupervised) |
|---|---|---|
| Needs labeled attack data | Yes | Isolation Forest/K-Means: No |
| Catches known attack types | Very well | Reasonably (Isolation Forest alone) |
| Catches brand-new/zero-day attacks | Poorly | Better |
| Best individual F1-score | 0.794 (XGBoost) | **0.819 (Isolation Forest)** |
| Notebook runtime | ~2 min | ~3 min |
| Added complexity | — | Moderate — 3 new techniques, but conceptually simple |

**This is an unambiguous upgrade** — v2 adds real capability (zero-day detection) at low added
complexity, and the added Isolation Forest even beats every v1 supervised model on this particular
test set.

---

## Limitations Carried Over from v1 / New to v2

- Same hyperparameter, cross-validation, and feature-selection gaps as v1 (addressed in v3)
- Isolation Forest and K-Means are still evaluated **independently** from the supervised models — the
  two paradigms run in parallel rather than genuinely combining (addressed in v5's hybrid approach)
- Isolation Forest's strong F1 here is partly a reflection of dataset characteristics (a clear
  statistical distinction between the "normal" traffic profile and NSL-KDD's attack profiles); it
  should not be assumed to generalize at the same strength to other datasets or live traffic without
  re-validation

---

## When to Use This Version

Use v2 if your goal is to demonstrate **both major ML paradigms** without the added complexity of
tuning, ensembling, or hybrid systems — a good middle-ground submission for the TE/BE track that's
still quick to explain in a viva.
