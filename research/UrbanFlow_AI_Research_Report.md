# UrbanFlow AI — Research Report
## Machine Learning-Based Urban Traffic Volume Estimation Using Temporal and Weather Features

**Author:** Aryan Gupta  
**Affiliation:** A.C. Patil College of Engineering, Kharghar  
**Version:** 2.0  
**Research area:** Machine Learning and Intelligent Transportation Systems

## Abstract

This project investigates regression methods for estimating traffic volume from temporal and weather-related variables in the Metro Interstate Traffic Volume dataset (UCI ID 492). The source contained 48,204 records. After timestamp parsing, validity filtering, exact-duplicate removal and timestamp consolidation, 40,575 unique timestamps remained. Thirteen features were engineered and the data were split chronologically into 32,460 training records and 8,115 test records.

Linear Regression, Random Forest and Extra Trees were compared. Extra Trees was tuned using RandomizedSearchCV with four chronological training folds. The tuned model produced observed test MAE 258.659, RMSE 469.319 and R² 0.9432. SHAP analysis showed the largest mean absolute contributions for hour-related variables. A chronological feature-set comparison found very similar mean CV MAE for all 13 features and a 12-feature set without raw hour.

**Scope:** These results concern same-hour estimation, not future traffic forecasting. The test partition was reused for several exploratory analyses, timestamp gaps remain, and no external validation has been performed. Test results are therefore exploratory rather than a pristine unbiased estimate of generalization.

**Keywords:** Traffic Volume Estimation; Extra Trees; Random Forest; Regression; SHAP; Feature Engineering; Chronological Validation.

## 1. Introduction and objective

Traffic volume varies over time and may be associated with calendar patterns, holidays and weather conditions. This project explores regression models that estimate traffic volume from time/calendar and weather observations associated with the same recorded timestamp.

**Research question:** How effectively can regression models estimate traffic volume using temporal and weather-related features associated with the same recorded timestamp?

The target is `traffic_volume`. The project does not yet claim one-hour-ahead or multi-hour-ahead forecasting.

## 2. Dataset

The project uses the [Metro Interstate Traffic Volume dataset](https://archive.ics.uci.edu/dataset/492/metro+interstate+traffic+volume) from the UCI Machine Learning Repository (ID 492). Source variables include holiday, temperature, rainfall, snowfall, cloud coverage, weather descriptions, timestamp and traffic volume.

| Dataset item | Count |
|---|---:|
| Original records | 48,204 |
| Consolidated unique timestamps | 40,575 |
| Training records | 32,460 |
| Test records | 8,115 |
| Input features | 13 |
| Gaps greater than one hour | 2,588 |

## 3. Data cleaning and timestamp consolidation

The workflow parsed `date_time`, converted numeric variables to numeric types, removed rows with invalid timestamps or missing target values, and removed exact duplicates. Repeated timestamps were checked for conflicting traffic-volume targets; none were identified in the recorded V2 run.

Repeated timestamps were consolidated by retaining the common traffic-volume value, taking the median of temperature and cloud coverage, and taking the maximum of rainfall and snowfall. These aggregation rules are methodological choices, not the only possible treatment of repeated observations.

There were 2,588 timestamp gaps greater than one hour. No artificial hourly rows were inserted. A previous row therefore cannot automatically be treated as the previous hour.

## 4. Feature engineering

Thirteen input features were used:

| Group | Features |
|---|---|
| Calendar/time | `hour`, `day_of_week`, `month`, `is_weekend` |
| Weather | `temp_C`, `clouds_all`, `rain_1h`, `snow_1h` |
| Holiday | `is_holiday` |
| Cyclical encoding | `hour_sin`, `hour_cos`, `day_sin`, `day_cos` |

Temperature was converted from Kelvin to Celsius. Sine/cosine encoding represents periodic relationships such as the adjacency of 23:00 and 00:00. The holiday indicator was reconstructed from the source holiday field before timestamp consolidation. The recorded processed data contained 53 positive holiday timestamps, so the holiday signal is sparse. A calendar-day variable was derived for inspection but was not part of the final 13 model inputs.

## 5. Experimental design

Records were sorted chronologically and split 80:20 without shuffling.

| Partition | Records |
|---|---:|
| Training | 32,460 |
| Test | 8,115 |

Median imputation was placed inside Scikit-learn pipelines. The initial comparison evaluated Linear Regression, Random Forest and Extra Trees. Extra Trees optimization used RandomizedSearchCV, 10 sampled configurations, four TimeSeriesSplit folds and negative MAE scoring.

The folds preserve row order but are not gap-aware calendar-time folds. Because the series has timestamp gaps, row-based folds may span unequal calendar durations.

## 6. Model comparison

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 808.845 | 1033.312 | 0.725 |
| Random Forest | 279.302 | 488.189 | 0.939 |
| Extra Trees | 274.171 | 487.668 | 0.939 |
| Tuned Extra Trees | 258.659 | 469.319 | 0.9432 |

The tuned Extra Trees configuration was `n_estimators=250`, `max_depth=12`, `min_samples_leaf=2`, and `max_features=0.9`. The best reported training cross-validation MAE was 281.643.

R² is not an accuracy percentage; an R² of 0.9432 must not be described as 94.32% prediction accuracy.

## 7. SHAP explainability

SHAP analysis used a reproducible sample of 300 test rows. Mean absolute SHAP values were:

| Feature | Mean absolute SHAP |
|---|---:|
| `hour_cos` | 1343.218 |
| `hour` | 422.376 |
| `is_weekend` | 283.124 |
| `hour_sin` | 219.714 |
| `day_cos` | 62.340 |
| `day_of_week` | 61.065 |
| `month` | 52.248 |
| `day_sin` | 48.536 |
| `temp_C` | 47.476 |
| `clouds_all` | 21.057 |
| `rain_1h` | 3.274 |
| `is_holiday` | 0.350 |
| `snow_1h` | 0.013 |

Hour-related features had the largest attribution magnitudes in this fitted model. SHAP describes model contributions, not causality. Correlated time variables may share attribution. Mean absolute SHAP measures magnitude and does not by itself show direction.

## 8. Feature ablation and validation

Recorded ablation results:

| Configuration | MAE | R² |
|---|---:|---:|
| All 13 features | 258.659 | 0.9432 |
| Without raw hour | 258.253 | 0.9434 |
| Without cyclical hour features | 260.139 | 0.9429 |
| Without all hour features | 1548.992 | 0.1577 |

Removing all hour-related features substantially degraded observed test performance. Removing raw hour alone changed the result only marginally. These ablation results are exploratory because they use the reused test partition.

Chronological training-fold feature comparison:

| Feature configuration | Mean CV MAE | Std CV MAE |
|---|---:|---:|
| All 13 features | 281.643 | 40.643 |
| Without raw hour | 282.003 | 41.065 |

The difference in mean CV MAE is only 0.360. This does not establish a meaningful performance advantage, but it provides no strong reason to remove raw hour. The 13-feature configuration is retained.

This is not a fully nested feature-selection experiment: Extra Trees hyperparameters were selected earlier using training-fold cross-validation. The feature comparison should also be interpreted cautiously.

## 9. Limitations and threats to validity

1. **Same-hour estimation:** predictors and target refer to the same timestamp; this is not advance forecasting.
2. **Timestamp gaps:** 2,588 gaps greater than one hour remain. A row shift would not necessarily represent a one-hour lag.
3. **Test reuse:** the test partition was examined during model comparison, tuning evaluation, SHAP and ablation. This creates possible selection bias and means the scores are not an untouched final estimate.
4. **Weather availability:** same-timestamp weather may not be known at the time an advance prediction would be made.
5. **Non-gap-aware folds:** row-based TimeSeriesSplit preserves order but not equal calendar duration or an explicit embargo.
6. **Sparse holiday signal:** only 53 positive holiday timestamps were recorded in the processed V2 data.
7. **SHAP attribution:** correlated features can share attribution; SHAP is not causal evidence.
8. **External validity:** no independent traffic dataset or real-world deployment has been used for validation.

## 10. Future work

- Define a forecast horizon, such as one hour ahead, and shift the target forward.
- Ensure every input is available at prediction time.
- Create lag features only after verifying exact timestamp differences and continuity.
- Use gap-aware chronological validation and consider nested model selection.
- Reserve a final period that is not used for feature or model selection.
- Evaluate on an independent traffic dataset and report performance across time periods.
- Compare additional time-series or sequence models only after a valid forecasting baseline is established.

## 11. Conclusion

UrbanFlow AI demonstrates an experimental workflow for same-hour traffic-volume estimation using temporal and weather-related information. In the recorded experiment, tuned Extra Trees produced the lowest observed test MAE among the evaluated configurations. SHAP highlighted temporal variables, and ablation indicated that hour-related information is important to the fitted model.

The findings are preliminary. Test-partition reuse, irregular timestamp gaps, same-timestamp weather availability and lack of external validation limit generalization claims. A future forecasting version must respect prediction-time information constraints and use a stronger chronological evaluation protocol.

## References

1. UCI Machine Learning Repository, *Metro Interstate Traffic Volume*: https://archive.ics.uci.edu/dataset/492/metro+interstate+traffic+volume
2. Scikit-learn documentation: https://scikit-learn.org/
3. SHAP documentation: https://shap.readthedocs.io/
