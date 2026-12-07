# UrbanFlow AI

Machine learning-based urban traffic volume estimation using temporal and weather features.

**Author:** Aryan Gupta  
**Affiliation:** A.C. Patil College of Engineering, Kharghar  
**Version:** 2.0  
**Status:** Experimental research project

## Overview

UrbanFlow AI studies regression models for estimating traffic volume from calendar/time and weather features associated with the same recorded timestamp. **This is same-hour estimation, not future-hour traffic forecasting.**

The project uses the [Metro Interstate Traffic Volume dataset](https://archive.ics.uci.edu/dataset/492/metro+interstate+traffic+volume) from the UCI Machine Learning Repository (dataset ID 492).

## Current experiment

| Item | Value |
|---|---:|
| Original dataset records | 48,204 |
| Consolidated unique hourly timestamps | 40,575 |
| Training records | 32,460 |
| Test records | 8,115 |
| Input features | 13 |
| Gaps greater than one hour | 2,588 |

Repeated timestamps were consolidated after checking that their traffic-volume targets did not conflict. Temperature and cloud coverage were aggregated with the median; rainfall and snowfall with the maximum. These are documented preprocessing choices, not universal rules.

## Models and observed results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 808.845 | 1033.312 | 0.725 |
| Random Forest | 279.302 | 488.189 | 0.939 |
| Extra Trees | 274.171 | 487.668 | 0.939 |
| Tuned Extra Trees | 258.659 | 469.319 | 0.9432 |

Tuned Extra Trees parameters: `n_estimators=250`, `max_depth=12`, `min_samples_leaf=2`, `max_features=0.9`. The reported best training cross-validation MAE was 281.643.

**Evaluation warning:** the chronological test partition was examined repeatedly during model comparison, hyperparameter evaluation, SHAP inspection, and feature ablation. The test results are therefore exploratory and should not be presented as an untouched, unbiased estimate of generalization performance.

## Explainability

SHAP analysis used a reproducible sample of 300 test rows. The largest mean absolute SHAP values were observed for `hour_cos`, `hour`, `is_weekend`, and `hour_sin`. SHAP describes model contributions, not causality. Correlated temporal features can share attribution.

## Repository structure

```text
UrbanFlow-AI/
├── README.md
├── requirements.txt
├── notebooks/
│   └── UrbanFlow_AI_V2_Final.ipynb
├── research/
│   └── UrbanFlow_AI_Research_Report.md
├── data/
│   └── README.md
├── results/
│   ├── urbanflow_model_comparison_v2.csv
│   ├── urbanflow_model_comparison_with_tuned_v2.csv
│   ├── urbanflow_feature_validation.csv
│   ├── urbanflow_ablation_results.csv
│   └── urbanflow_shap_importance.csv
└── images/
    └── README.md (instructions to regenerate SHAP plots)
```

## Run the project

1. Open `notebooks/UrbanFlow_AI_V2_Final.ipynb` in Google Colab or Jupyter.
2. Run cells from top to bottom.
3. The notebook fetches the dataset from UCI using `ucimlrepo`.
4. Generated CSVs and SHAP plots are saved in the `urbanflow_outputs/` directory.

See `requirements.txt` for dependencies. The dataset is not redistributed in this repository; the notebook fetches it from the UCI source.

## Limitations

- Same-hour estimation, not future forecasting.
- The series contains gaps greater than one hour; missing hours were not filled.
- The test partition was reused for exploratory analysis, creating possible selection bias.
- Same-timestamp weather observations may not be available in advance in a real forecasting setting.
- SHAP importance is not causal evidence.
- No independent external traffic dataset has been used for validation yet.

## Next research steps

- Define an explicit forecast horizon and shift the target accordingly.
- Use only predictors available at prediction time.
- Build lag features only after checking timestamp continuity.
- Adopt gap-aware, nested chronological validation and reserve a final untouched test period.
- Evaluate on a separate traffic dataset.

## References

1. UCI Machine Learning Repository, [Metro Interstate Traffic Volume](https://archive.ics.uci.edu/dataset/492/metro+interstate+traffic+volume).
2. scikit-learn documentation: https://scikit-learn.org/
3. SHAP documentation: https://shap.readthedocs.io/

---

This repository documents an experimental academic project. Reported metrics are not a claim of real-world deployment readiness or future forecasting accuracy.
