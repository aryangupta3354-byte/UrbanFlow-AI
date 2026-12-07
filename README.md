# UrbanFlow AI

Machine learning-based urban traffic volume estimation using temporal and weather features.

**Author:** Aryan Gupta  
**Affiliation:** A.C. Patil College of Engineering, Kharghar  
**Project version:** 2.0  
**Status:** Experimental research project

## Overview

UrbanFlow AI explores regression models for estimating traffic volume from timestamp-related and weather-related features. The current implementation performs **same-hour traffic-volume estimation**; it is not a future-hour forecasting system.

The project uses the [Metro Interstate Traffic Volume dataset](https://archive.ics.uci.edu/dataset/492/metro+interstate+traffic+volume) from the UCI Machine Learning Repository.

## Dataset and preprocessing

- Original records: 48,204
- Processed unique hourly timestamps: 40,575
- Training records: 32,460
- Test records: 8,115
- Input features: 13

Preprocessing included timestamp parsing, numeric conversion, removal of invalid timestamp/target rows, removal of exact duplicates, and consolidation of records sharing a timestamp. Traffic volume was retained after verifying that repeated timestamps did not have conflicting target values. Temperature and cloud coverage were aggregated using the median; rainfall and snowfall using the maximum.

The resulting time series contains 2,588 gaps greater than one hour. These gaps were not filled artificially.

## Models evaluated

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 808.845 | 1033.312 | 0.725 |
| Random Forest | 279.302 | 488.189 | 0.939 |
| Extra Trees | 274.171 | 487.668 | 0.939 |
| Tuned Extra Trees | 258.659 | 469.319 | 0.9432 |

The tuned Extra Trees configuration was:

- `n_estimators=250`
- `max_depth=12`
- `min_samples_leaf=2`
- `max_features=0.9`

The reported tuned-model test metrics are the observed results from this experiment. The test set was examined repeatedly during model comparison and feature analysis, so these metrics should not be treated as an untouched, unbiased final estimate of generalization.

## Explainability and feature analysis

SHAP analysis was performed on a sample of 300 test records. Hour-related features, particularly `hour_cos`, showed the largest mean absolute SHAP values.

Feature ablation indicated that removing all hour-related features substantially reduced performance. Chronological training-set cross-validation compared all 13 features against a 12-feature set without raw `hour`; the 13-feature set had a slightly lower mean CV MAE (281.643 vs. 282.003).

SHAP values describe model contributions, not causal effects. Correlated time features may share attribution.

## Current limitations

1. The task is same-hour estimation, not future traffic forecasting.
2. The dataset contains missing hourly timestamps.
3. The test set was reused for exploratory comparisons, which can introduce selection bias.
4. Weather observations correspond to the target timestamp and may not be available in advance.
5. The model has not been independently validated on another traffic dataset or deployed in a real traffic-management environment.

## Future work

- Develop leakage-aware one-hour-ahead and multi-hour-ahead forecasting experiments.
- Add lagged traffic-volume features only after verifying timestamp intervals and prediction-time availability.
- Use gap-aware chronological validation.
- Evaluate on an independent traffic dataset.
- Compare additional time-series and deep-learning approaches.

## Repository contents

Project notebooks, result tables, explainability plots, and the full research report will be added as they are prepared and verified. The dataset itself is not redistributed here; use the UCI source linked above and follow its terms.

## Tools

- Python
- pandas and NumPy
- scikit-learn
- SHAP
- Google Colab

## Research integrity note

This repository documents an experimental academic project. Reported metrics are not a claim of real-world deployment readiness or future forecasting accuracy.
