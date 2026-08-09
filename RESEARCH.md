# Research README — Iteration History, Upgrades, Downgrades & Trade-offs

**Project:** AI-Powered Network Intrusion Detection System for Defense Cybersecurity
**ML Bubble 2026 — Defense & National Security (India)**

This document tracks *how* the project evolved from v1 to v5, decision by decision — including a real
correctness bug found along the way — and is written for anyone (an evaluator, a future collaborator,
or the author six months from now) who wants to understand not just the final results, but the actual
research process that produced them.

---

## Methodology of This Document

For each version transition, we classify the change as:
- **⬆️ Upgrade** — strictly better on the metric(s) that matter, no meaningful downside
- **↔️ Trade-off** — better on one axis, worse on another (e.g. performance vs. runtime)
- **➡️ Neutral/Exploratory** — doesn't change headline performance, but adds understanding, rigor, or
  optionality
- **⬇️ Downgrade / Negative Result** — the change made something worse, disclosed honestly

---

## v1 → v2: Adding Unsupervised Learning

**Change:** added PCA, Isolation Forest, and K-Means (Section 12), leaving the supervised pipeline
untouched.

**Classification: ⬆️ Upgrade**

| Metric | v1 | v2 |
|---|---|---|
| Best F1 (any method) | 0.794 (XGBoost) | **0.819 (Isolation Forest)** |
| Attack types detectable | Only those in training data | Known attacks (supervised) + statistical anomalies (unsupervised) |
| Runtime | ~2 min | ~3 min |

**Why an upgrade, not a trade-off:** the added runtime cost (≈1 extra minute) is negligible relative to
the new capability gained (zero-day-style detection with zero attack labels). No existing capability
was removed or degraded.

**Risk noted at the time:** Isolation Forest's strong performance here is somewhat dataset-specific —
NSL-KDD's "normal" traffic profile is statistically distinct enough that isolation-based anomaly
detection works unusually well. This should be re-validated on any other dataset before assuming the
same margin holds.

---

## v2 → v3: Cross-Validation, Hyperparameter Tuning, Feature Selection

**Change:** added rigorous evaluation (Section 13), systematic tuning (Section 14), and feature
selection (Section 15).

**Classification: ↔️ Trade-off (net positive)**

| Metric | v2 | v3 |
|---|---|---|
| Best supervised F1 | 0.794 (default XGBoost) | 0.804 (tuned XGBoost, top-20 features) — feature
  selection improved it |
| Tuned XGBoost F1 (before feature selection) | — | 0.778 — **worse** than the default 0.794 |
| Evaluation rigor | Single split | 5-fold CV + single split |
| Runtime | ~3 min | ~5 min |

**The trade-off, made explicit:** hyperparameter tuning on its own actually *decreased* XGBoost's
held-out F1 (0.794 → 0.778), because RandomizedSearchCV optimizes against the training distribution
(via CV), while the official NSL-KDD test set has a deliberate distribution shift (attack types the
training set never saw). Tuning found a configuration that was measurably *better on paper* (CV F1 ≈
0.998 on the search subsample) but *worse in the harder, more realistic evaluation*. This is arguably
the most important methodological finding of the whole project: **a higher cross-validation score does
not guarantee a higher real-world score when the deployment distribution differs from the training
distribution** — which is exactly the situation a defense IDS would face against genuinely novel
attacks.

Feature selection then recovered and exceeded the original baseline (0.778 → 0.804), suggesting the
minor features were adding noise that hurt generalization to the shifted test set specifically.

**Runtime cost:** roughly 60% longer than v2, driven by the 5-fold CV (which refits each model 5 times)
and the RandomizedSearchCV search (15 candidates × 3-fold CV × 2 models).

**Verdict:** net positive — the final number (0.804) beats v2's baseline (0.794), and the negative
sub-result (tuning alone) is *more* valuable to the research narrative than a clean monotonic
improvement would have been, because it surfaces a real, generalizable lesson about distribution shift.

---

## v3 → v4: Ensembling, Cost-Sensitive Thresholds, More Unsupervised Methods

**Change:** added Voting/Stacking classifiers (Section 16), cost-sensitive threshold tuning
(Section 17), and One-Class SVM / LOF / DBSCAN (Section 18).

**Classification: Mixed — ➡️ Neutral (ensembling) + ⬆️ Upgrade (threshold tuning) + ➡️ Neutral/Exploratory (more unsupervised methods)**

### Ensembling (Section 16): ➡️ Neutral / Negative-but-Informative

| Model | F1-Score |
|---|---|
| XGBoost (tuned, single) | **0.7776** |
| Stacking Classifier | 0.7763 |
| Voting Classifier | 0.7636 |

Neither ensemble beat the single best model. **Classified as neutral, not a downgrade**, because no
capability was lost — the notebook still carries the single-model result forward — but it's an honest
negative result worth reporting: the three base models weren't diverse enough in their errors for
ensembling to pay off on this dataset.

### Threshold Tuning (Section 17): ⬆️ Clear Upgrade — the best change in the whole project

| Threshold | F1-Score | Recall | Total Cost |
|---|---|---|---|
| 0.50 (default) | 0.7776 | 0.6502 | 22,728 |
| **0.05 (cost-optimal)** | **0.8441** | **0.7485** | **16,457 (−27.6%)** |

This single change produced a **+0.066 F1 improvement** — larger than the combined effect of tuning
(Section 14) and feature selection (Section 15) in v3. It cost effectively zero additional model
training; the threshold is chosen after the model already exists. **Best effort-to-result ratio of any
technique in the entire project.**

### More Unsupervised Methods (Section 18): ➡️ Neutral/Exploratory

Adds optionality (5 unsupervised methods instead of 2) without changing the recommended production
pipeline. One-Class SVM scored highest (F1 = 0.848) but only on a 5,000-row subsample due to poor
scalability — a trade-off between predictive strength and practical deployability that's flagged
explicitly rather than glossed over.

**Runtime cost of v4 overall:** ~9 minutes, nearly double v3 — driven mainly by the Stacking
Classifier's internal cross-validation and the SVM-based methods.

**Verdict:** strong net upgrade, entirely earned by Section 17. If a future iteration needed to cut
scope for time, Section 17 (threshold tuning) is the one technique in the entire project that should
never be cut.

---

## v4 → v5: Genuine Hybrid Integration

**Change:** added anomaly-score-as-a-feature (Section 19) and cluster-based pseudo-labeling
(Section 20) — the first sections where unsupervised output directly feeds into supervised training,
rather than the two paradigms running independently.

**Classification: ↔️ Trade-off, with one ⬆️ Upgrade and one ⬇️ Downgrade component**

### Section 19 (feature-level hybrid): ⬆️ Small Upgrade

| Model | F1-Score |
|---|---|
| XGBoost (41 features) | 0.7776 |
| XGBoost (41 features + anomaly score) | **0.7949** |

+0.017 F1 for one extra feature — modest but real, and the anomaly score's #28/42 importance ranking
confirms it's contributing genuine signal, not noise the model ignores.

### Section 20 (label-level hybrid): ⬇️ Downgrade — disclosed negative result

| Approach | F1-Score |
|---|---|
| 5% real labels only | 0.7905 |
| 5% real + K-Means pseudo-labels | **0.6836 (worse)** |
| 100% real labels (upper bound) | 0.7939 |

This is the one unambiguous downgrade in the whole project's iteration history. Pseudo-labeling with
10-cluster K-Means made the low-label model **meaningfully worse**, not better, despite 93.1%
pseudo-label agreement with ground truth in our simulation check. The mechanism: with only ~7% of
pseudo-labels wrong, but those errors clustered in specific regions of the feature space (rather than
scattered randomly), the model learned a biased decision boundary in those regions.

**Why this negative result was kept in the final notebook rather than removed or "fixed" until it
worked:** a project that only reports successes is systematically less credible and less useful than
one that reports what was tried and what didn't work, with a clear explanation of why. This result
also directly follows from — and is fully consistent with — the moderate silhouette score (0.341)
found back in Section 12.3, so it isn't an isolated anomaly; it's confirmed by an earlier, independent
piece of evidence in the same notebook.

**Runtime cost:** ~12 minutes total, the longest of any version — Section 20 alone adds a full
10-cluster K-Means fit over the complete 126K-row training set plus another XGBoost training run.

**Verdict:** net trade-off. v5 is the most conceptually complete version (it's the only one that
attempts genuine paradigm integration, as originally identified as the highest-leverage remaining gap
after v4), but it does not raise the project's best headline F1-score above v4's 0.844 — that number,
from threshold tuning, remains the best result across all five versions and is still the one saved as
the primary deployment artifact even within v5's own notebook.

---

## Cross-Cutting Issue: The Label-Encoding Bug

**When found:** mid-way through building v4, while reviewing why a cost-sensitive threshold search was
producing a counter-intuitive result (optimal threshold moving in the wrong direction relative to the
stated cost weighting).

**Root cause:** `LabelEncoder().fit(['normal', 'attack'])` does not preserve the order passed to
`fit()` — it always sorts classes alphabetically, silently producing `attack=0, normal=1`. Every
unlabeled `precision_score`/`recall_score`/`f1_score`/`roc_auc_score` call in the notebooks (which
default to `pos_label=1`) was therefore scoring **normal-traffic detection**, not **attack detection**
— the inverse of the project's actual goal.

**Scope of impact:** every summary metric in every version (v1–v4, as they existed before the fix) was
affected. The individually-labeled `classification_report()` outputs were **not** affected (they
explicitly name each class), so those numbers were trustworthy throughout.

**Fix applied:** replaced `LabelEncoder` with an explicit mapping class (`attack=1, normal=0`) in the
preprocessing section, applied identically to all five notebooks, followed by a full re-execution of
every version to regenerate correct results. All numbers in every README reflect the **post-fix**,
verified results.

**Research process lesson:** the bug was caught not by inspecting the encoding directly, but by
noticing that a downstream *result* (the threshold search direction) didn't match the stated theory.
This is a useful general debugging pattern for ML pipelines: **when a result contradicts a clear
theoretical prediction, check the label semantics before assuming the theory or the search algorithm is
wrong.**

---

## Summary Table: Version-by-Version Classification

| Transition | Classification | Headline Metric Change | Runtime Change |
|---|---|---|---|
| v1 → v2 | ⬆️ Upgrade | F1 0.794 → 0.819 | +1 min |
| v2 → v3 | ↔️ Trade-off (net positive) | F1 0.794 → 0.804 (via a −0.016 dip then recovery) | +2 min |
| v3 → v4 | ⬆️ Upgrade (driven by threshold tuning) | F1 0.804 → 0.844 | +4 min |
| v4 → v5 | ↔️ Trade-off | F1 unchanged at project level (0.844 remains best); +0.017 / −0.107 on two sub-experiments | +3 min |

**Overall trajectory: v1 → v4 is a clean upgrade path. v5 is where the project shifts from "does it get
better" to "how much do we understand about why," which is a different and equally legitimate kind of
progress — but it should be presented as such, not oversold as a pure performance win.**
