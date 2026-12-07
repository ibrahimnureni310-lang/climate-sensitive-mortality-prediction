# climate-sensitive-mortality-prediction
End-to-end machine learning solution predicting climate-sensitive mortality risk


# Climate-Sensitive Mortality Risk Prediction

An end-to-end machine learning project predicting whether mortality events in rural and peri-urban communities are climate-sensitive (`1`) or non-climate-sensitive (`0`) using demographic, temporal, and meteorological data (2007–2022).

## Objective & Data
* **Goal:** Identify high-risk populations, peak seasonal windows, and vulnerable areas—including **previously unmonitored villages**—to support proactive public health interventions.
* **Dataset:** `3,146` training records (`39` locations) and `1,030` test records (`11` geographically unseen locations), with `0` missing values and a `65.1% / 34.9%` target split.

## Key Findings
* **Age Divide (`r = -0.44`):** Climate-sensitive mortality is heavily concentrated among infants and children under 5 (**median age: 1.0 yr** vs. **46.0 yrs** for non-climate deaths).
* **Seasonal & Weather Patterns:** Mortality peaks mid-year (**May–June**) and at year-end (**Nov–Dec**), with climate-sensitive deaths showing higher median rainfall and extreme storm outliers (`>15 mm`) across both Rural (`65.7%`) and Peri-urban (`64.1%`) zones.

## Methodology & Results
* **Validation Strategy:** Used **5-Fold `StratifiedGroupKFold` grouped by `location`** so every validation fold tested generalization on completely unseen villages, preventing spatial data leakage.
* **Pipeline & Features:** Engineered `log_age`, `is_under_5`, `is_elderly`, cyclical calendar features (`month_sin`, `month_cos`), diurnal `temp_range`, `log_precipitation`, and administrative `district` inside a leak-free `ColumnTransformer`.

| Model | F1-Score | ROC-AUC | Recall | Accuracy |
| :--- | :---: | :---: | :---: | :---: |
| **Tuned Random Forest (`max_depth=6`, `n_estimators=400`)** | **0.8101** | **0.7780** | **0.8354** | **0.7457** |
| Baseline Random Forest | 0.8041 | 0.7711 | 0.8666 | 0.7378 |
| Logistic Regression (Baseline) | 0.8021 | 0.7473 | 0.8588 | 0.7368 |
| HistGradientBoosting | 0.7931 | 0.7518 | 0.8276 | 0.7311 |

## Recommendations
* Prioritize pediatric and maternal climate-health interventions ahead of the **May–June** and **November–December** surges.
* Future work: Incorporate **7- to 21-day lagged weather features** to reduce false positives among younger age groups.

## Files
* `Project_on_climate_risk_Health_pred.ipynb` — Complete EDA, preprocessing, modeling, and error analysis notebook.
* `climate_risk_predictions.csv` — Final class and probability predictions for `Test.csv`.
