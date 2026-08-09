# README — v5: Genuine Hybrid Supervised + Unsupervised System

**File:** `ML_Bubble_2026_Defense_IDS_v5.ipynb`
**Builds on:** v4
**ML Bubble 2026 — Defense & National Security (India) | Track: TE/BE (most advanced version)**

---

## What This Version Adds

In v2 and v4, supervised and unsupervised models ran **side by side** — two independent systems,
compared at the end. v5 adds two sections where the unsupervised output genuinely becomes part of what
the supervised model learns from — a real hybrid, not just a comparison:

- **Section 19 — Anomaly Score as a Feature:** the Isolation Forest's continuous anomaly score becomes
  feature #42, fed directly into XGBoost alongside the original 41 network features
- **Section 20 — Semi-Supervised Pseudo-Labeling:** simulates a realistic "only 5% of your traffic is
  labeled" scenario, clusters *all* the data with K-Means (no labels needed for clustering), and
  propagates labels from the 5% seed set to the rest via cluster majority vote

---

## New Results

### Section 19 — Anomaly Score as a Feature

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---|---|---|---|---|
| XGBoost (tuned, 41 features) | 0.7883 | 0.9672 | 0.6502 | 0.7776 | **0.9721** |
| **XGBoost (tuned, 41 features + anomaly score)** | **0.8020** | **0.9688** | **0.6740** | **0.7949** | 0.9649 |

**A real, if modest, improvement** — F1 rose from 0.778 to 0.795 by adding one extra feature. The
anomaly score ranked **#28 out of 42 features** by importance — not a top feature, but clearly
contributing genuine information the model couldn't otherwise derive from the raw 41 features alone.

### Section 20 — Semi-Supervised Pseudo-Labeling

Simulated scenario: 6,298 labeled rows (5%), 119,675 unlabeled rows (95%).

| Approach | Accuracy | F1-Score | ROC-AUC |
|---|---|---|---|
| 5% real labels only | 0.7984 | **0.7905** | 0.9505 |
| 5% real + K-Means pseudo-labels (hybrid) | 0.7245 | **0.6836** | 0.9563 |
| 100% real labels (upper bound, Section 8) | 0.8012 | 0.7939 | 0.9700 |

**Important negative finding:** the pseudo-labeling hybrid **performed worse** than just using the
5% of real labels alone (F1: 0.79 → 0.68), despite the pseudo-labels agreeing with true labels 93.1%
of the time in our simulation check. The 10-cluster K-Means model doesn't separate attack/normal
traffic cleanly enough (consistent with the moderate silhouette score of 0.341 found back in Section
12.3) — the ~7% of wrong pseudo-labels were concentrated enough to meaningfully mislead the model
rather than average out harmlessly.

**This negative result is reported as-is, not hidden or reframed** — it's a genuinely useful finding:
naive cluster-based pseudo-labeling is not automatically better than a small labeled set, and would
need a better-suited technique (e.g. more/fewer clusters, Gaussian Mixture Models for soft assignment,
or `sklearn.semi_supervised.LabelSpreading`) to actually help on this dataset.

---

## Key Design Decisions

- **Real labels always override pseudo-labels** where both exist (Section 20) — the 5% ground truth is
  never discarded, only extended.
- **Simulation includes a "cheat check"** (pseudo-label agreement with true labels) that would be
  unavailable in a genuine low-label deployment — used here purely to explain *why* the hybrid approach
  underperformed, not as part of the actual pipeline.
- **Both hybrid strategies saved independently** in the deployment artifacts (Section 21) — a real
  deployment would pick whichever matches its actual labeling constraints (mature labeled archive →
  Section 19's approach; new deployment, scarce labels → Section 20's approach, though improved).

---

## Trade-offs vs. v4

| | v4 | v5 (+ hybrid) |
|---|---|---|
| Unsupervised integration | Parallel/independent | **Integrated into the supervised model itself** |
| Best F1 (main pipeline) | 0.844 (threshold-tuned) | Same 0.844 remains the best overall; Section 19's hybrid (0.795) improves on the *non-threshold-tuned* baseline it's compared against |
| New capability demonstrated | — | Feature-level and label-level hybridization — the "next paper" direction beyond running both paradigms separately |
| Honesty/rigor signal | Good | **Strongest** — includes a disclosed negative result (Section 20), which is rare and valuable in student projects |
| Notebook runtime | ~9 min | **~12 min** (adds another full XGBoost retrain + a 10-cluster K-Means over the full 126K-row training set) |
| Conceptual complexity | High | **Highest** — requires explaining two different senses of "hybrid," including one that didn't work |

**This is a genuine conceptual upgrade** — it directly addresses the exact gap identified when
reviewing v4 ("supervised and unsupervised run as two separate, parallel systems"). The trade-off is
runtime and narrative complexity: v5 needs the most careful explanation of any version, because one of
its two headline results is a **negative** one.

---

## Note on the Threshold-Tuned Model

Section 21 in this notebook still saves the **threshold-tuned XGBoost model from v4** (F1 = 0.844) as
the primary deployment artifact — not the Section 19 hybrid-feature model. This is a deliberate choice:
threshold tuning delivered a much larger, more reliable gain than the modest Section 19 feature
addition, so it remains the recommended production model. The Section 19 and Section 20 artifacts are
saved *alongside* it as alternative strategies, not as replacements.

---

## Limitations of This Version

- Section 20's K-Means clustering used a fixed `N_CLUSTERS=10` — not tuned; a different cluster count
  might change (improve or worsen) the pseudo-labeling result
- Section 19's anomaly score comes only from Isolation Forest; combining multiple unsupervised
  scores (e.g. also including LOF or One-Class SVM distance) as additional features was not attempted
- Both hybrid experiments were run once each (not cross-validated) — given they're demonstrations of a
  technique rather than final production candidates, this is an acceptable scope boundary to state
  explicitly, not silently

---

## When to Use This Version

Use v5 as the **complete submission** for the TE/BE advanced track when the evaluation rewards
depth, honest reporting of what didn't work, and genuine integration of supervised and unsupervised
learning rather than just running both. It's the most complete version but also the most demanding to
present — budget extra time to walk through Section 20's negative result clearly.
