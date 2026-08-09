# Comprehensive README — AI-Powered Network Intrusion Detection System

**ML Bubble 2026 — Machine Learning Awareness & Skill Building Challenge**
**Track:** TE/BE — Design & Solve (Advanced)
**Domain:** Defense & National Security — India
**Versions covered:** v1 through v5

---

## 📌 Problem Statement

Military, government, and critical-infrastructure networks in India face constant and evolving
cyberattacks — denial-of-service floods, network probing/reconnaissance, unauthorized remote access,
and privilege-escalation exploits. Traditional signature-based intrusion detection cannot keep pace
with novel or modified attack variants.

**Why Machine Learning:** network traffic has measurable statistical patterns that differ between
normal and malicious activity. A supervised model can learn these patterns from history; an
unsupervised model can flag statistical anomalies without ever having seen a labeled example of a
given attack — together they cover both known and unknown threats.

---

## 📊 Dataset

**NSL-KDD** — 125,973 training records, 22,544 test records, 41 network traffic features. All five
versions use the **official train/test split** (not a random split), which deliberately includes
attack sub-types in the test set that never appear in training — a harder, more realistic evaluation
than most tutorials use.

---

## 🗂️ The Five Versions at a Glance

| Version | Adds | Best Result | Runtime |
|---|---|---|---|
| **v1** | Supervised baseline: Logistic Regression, Random Forest, XGBoost | F1 = 0.794 (XGBoost) | ~2 min |
| **v2** | + Unsupervised: PCA, Isolation Forest, K-Means | F1 = 0.819 (Isolation Forest) | ~3 min |
| **v3** | + Cross-validation, hyperparameter tuning, feature selection | F1 = 0.804 (tuned XGBoost, top-20 features) | ~5 min |
| **v4** | + Ensembling, cost-sensitive threshold tuning, more unsupervised methods | **F1 = 0.844** (threshold-tuned XGBoost) | ~9 min |
| **v5** | + Genuine hybrid: anomaly score as a feature, semi-supervised pseudo-labeling | F1 = 0.795 (hybrid feature) / 0.684 (pseudo-labeling, a disclosed negative result) | ~12 min |

**The single best-performing configuration across all five versions is v4's cost-sensitive
threshold tuning: F1 = 0.844**, and this remains the recommended deployment model even in v5.

---

## 📈 Full Results Table (Primary Supervised Models)

| Version | Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---|---|---|---|---|---|
| v1 | XGBoost (default) | 0.8012 | 0.9684 | 0.6727 | 0.7939 | 0.9700 |
| v1 | Random Forest (default) | 0.7741 | 0.9669 | 0.6245 | 0.7589 | 0.9645 |
| v1 | Logistic Regression | 0.7539 | 0.9253 | 0.6176 | 0.7408 | 0.8714 |
| v2 | Isolation Forest (unsupervised) | — | 0.8340 | 0.8043 | 0.8189 | — |
| v3 | XGBoost (tuned, top-20 features) | 0.8095 | — | — | 0.8040 | 0.9683 |
| v4 | XGBoost (tuned, Stacking Classifier) | 0.7873 | 0.9673 | 0.6483 | 0.7763 | 0.9613 |
| v4 | **XGBoost (tuned, cost-optimal threshold 0.05)** | — | 0.9676 | **0.7485** | **0.8441** | — |
| v4 | One-Class SVM (subsampled) | — | 0.7702 | 0.9440 | 0.8483 | — |
| v5 | XGBoost + Isolation Forest anomaly score | 0.8020 | 0.9688 | 0.6740 | 0.7949 | 0.9649 |
| v5 | 5% labels + K-Means pseudo-labels | 0.7245 | — | — | 0.6836 | 0.9563 |

*(Precision/Recall/F1 throughout are for the **attack** class — correctly detecting real intrusions.)*

---

## 🧠 What Each Version Teaches

- **v1** answers: *can ML tell normal from attack traffic at all?* Yes, with high precision but
  moderate recall — the model rarely cries wolf, but misses a meaningful share of real attacks.
- **v2** answers: *can we catch attacks we've never labeled?* Yes — Isolation Forest, trained with
  zero attack labels, actually beat every v1 supervised model on F1.
- **v3** answers: *is our evaluation actually rigorous?* Cross-validation revealed training-distribution
  scores near 0.999 F1 — dramatically higher than the ~0.79 official test F1 — which is the clearest
  possible demonstration of why the official train/test split (with its deliberate distribution shift)
  matters more than an inflated same-distribution number.
- **v4** answers: *how would we actually deploy this?* Cost-sensitive threshold tuning delivered the
  single biggest improvement of the whole project (F1 0.778 → 0.844) by encoding a simple, defensible
  fact: missing an attack is worse than a false alarm.
- **v5** answers: *can supervised and unsupervised learning genuinely combine, not just coexist?*
  Partially — feature-level fusion helped a little; naive pseudo-labeling hurt. Both are honest,
  reportable findings.

---

## ⚙️ How to Run Any Version

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost joblib
```

Open the desired `ML_Bubble_2026_Defense_IDS_v{N}.ipynb` in Jupyter or Colab and run all cells top to
bottom. Each notebook automatically downloads the NSL-KDD train/test CSVs — no manual download needed.
Each version is self-contained (it includes everything from all prior versions), so you only need to
run the *one* version you intend to submit.

---

## 🔧 A Correctness Fix Applied Across All Versions

An earlier internal draft had a label-encoding bug: `LabelEncoder` silently alphabetizes classes,
producing `attack=0, normal=1` even when `.fit(['normal', 'attack'])` was called — the order you pass
in doesn't control the result. Since every unlabeled `precision_score`/`recall_score`/`f1_score`/
`roc_auc_score` call defaults to scoring class `1`, every summary metric in that early draft was
actually measuring **normal-traffic detection**, not **attack detection** — the opposite of the
project's goal.

This was caught during review (visible from an inverted cost-sensitive threshold result — the "optimal"
threshold was moving in the wrong direction) and fixed with an explicit mapping (`attack=1, normal=0`)
in the preprocessing step, applied identically across all five versions. All notebooks currently
provided have been **re-executed after the fix**, with zero runtime errors confirmed in every cell.

Per-class `classification_report()` outputs (which explicitly label each row) were unaffected by this
bug and were correct throughout — only the unlabeled aggregate metrics needed correcting. See the
**Research README** for the full before/after comparison and what changed as a result.

---

## 🗂️ Repository Structure

```
kavachNIDS/
│
├── Iteration v1/
│   ├── README.md
│   ├── kavachNIDS_v1.ipynb
│   ├── ids_categorical_encoders.joblib
│   ├── ids_scaler.joblib
│   ├── ids_target_encoder.joblib
│   └── ids_xgboost_model.joblib
│
├── Iteration v2/
│   ├── README.md
│   ├── kavachNIDS_v2.ipynb
│   ├── ids_categorical_encoders.joblib
│   ├── ids_isolation_forest.joblib
│   ├── ids_kmeans_clusterer.joblib
│   ├── ids_pca_transformer.joblib
│   ├── ids_scaler.joblib
│   ├── ids_target_encoder.joblib
│   └── ids_xgboost_model.joblib
│
├── Iteration v3/
│   ├── README.md
│   ├── kavachNIDS_v3.ipynb
│   ├── ids_categorical_encoders.joblib
│   ├── ids_isolation_forest.joblib
│   ├── ids_kmeans_clusterer.joblib
│   ├── ids_pca_transformer.joblib
│   ├── ids_scaler.joblib
│   ├── ids_selected_features.joblib
│   ├── ids_target_encoder.joblib
│   └── ids_xgboost_model.joblib
│
├── Iteration v4/
│   ├── README.md
│   ├── kavachNIDS_v4.ipynb
│   ├── ids_best_model.joblib
│   ├── ids_categorical_encoders.joblib
│   ├── ids_decision_threshold.joblib
│   ├── ids_isolation_forest.joblib
│   ├── ids_kmeans_clusterer.joblib
│   ├── ids_local_outlier_factor.joblib
│   ├── ids_one_class_svm.joblib
│   ├── ids_pca_transformer.joblib
│   ├── ids_scaler.joblib
│   ├── ids_selected_features.joblib
│   └── ids_target_encoder.joblib
│
├── Iteration v5/
│   ├── README.md
│   ├── kavachNIDS_v5.ipynb
│   ├── ids_best_model.joblib
│   ├── ids_categorical_encoders.joblib
│   ├── ids_decision_threshold.joblib
│   ├── ids_hybrid_feature_model.joblib
│   ├── ids_isolation_forest.joblib
│   ├── ids_kmeans_clusterer.joblib
│   ├── ids_local_outlier_factor.joblib
│   ├── ids_one_class_svm.joblib
│   ├── ids_pca_transformer.joblib
│   ├── ids_pseudolabel_cluster_model.joblib
│   ├── ids_scaler.joblib
│   ├── ids_selected_features.joblib
│   └── ids_target_encoder.joblib
│
├── .gitignore
├── CONCLUSION.md
├── JUSTIFICATION.md
├── README.md
└── RESEARCH.md
```

---

## 🚀 Deployment Considerations (Summary — see individual READMEs for full detail)

- **Recommended production model:** v4's threshold-tuned XGBoost (F1 = 0.844), saved as
  `ids_best_model.joblib` with its decision threshold in `ids_decision_threshold.joblib`
- **Recommended safety net:** Isolation Forest (`ids_isolation_forest.joblib`) run in parallel for
  zero-day detection
- **Latency:** sub-millisecond inference per record on CPU; scales with batching
- **Retraining cadence:** attacker techniques evolve; scheduled retraining (e.g. monthly) with drift
  monitoring is recommended
- **Alert fatigue:** the 5:1 false-negative:false-positive cost ratio used in threshold tuning is
  illustrative — a real deployment should derive this from actual incident-response cost data
- **Data sensitivity:** NSL-KDD stands in for classified/sensitive real network telemetry, which would
  need to remain on secured, accredited infrastructure in a genuine deployment

---

## 📚 Dataset Citation

M. Tavallaee, E. Bagheri, W. Lu, and A. Ghorbani, "A Detailed Analysis of the KDD CUP 99 Data Set,"
IEEE CISDA, 2009. Dataset: [NSL-KDD, UNB CIC](https://www.unb.ca/cic/datasets/nsl.html)

---

## 👤 Author

Submitted for **ML Bubble 2026** — Defense & National Security (India) track.
