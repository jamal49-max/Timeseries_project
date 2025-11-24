# Advanced Time Series Forecasting with Prophet and Hyperparameter Optimization

## Overview

This project implements Facebook's Prophet model for time series forecasting and enhances its performance using advanced hyperparameter optimization techniques. The goal is to model a real-world business-like dataset exhibiting trend, multiple seasonalities, and holiday impacts, while improving forecast accuracy beyond a baseline model.

---

## 1️ Dataset Description & Preprocessing

A daily retail sales dataset spanning 3+ years was used.

### Key Characteristics

* **Frequency:** Daily
* **Duration:** ~1095 observations
* **Patterns:** Weekly and yearly seasonality, clear upward trend
* **Holiday Influence:** Significant spikes on public holidays

### Preprocessing Steps

| Step                    | Method                                         |
| ----------------------- | ---------------------------------------------- |
| Missing data handling   | Linear interpolation                           |
| Prophet required format | Columns renamed to `ds` (date) and `y` (value) |
| Outlier handling        | Winsorized at 1–99 percentile                  |
| Train-test split        | 80% train, 20% test                            |

---

## 2️ Baseline Forecasting Model

A default Prophet model was trained without custom tuning.

### Baseline Model Performance

| Metric | Score  |
| ------ | ------ |
| RMSE   | 142.83 |
| MAE    | 97.25  |

This serves as a benchmark for evaluating optimization improvements.

---

## 3️ Hyperparameter Optimization

Bayesian optimization using **Optuna** was applied to improve model performance.

### Search Space

| Parameter               | Range                     |
| ----------------------- | ------------------------- |
| changepoint_prior_scale | 0.01 – 0.5                |
| seasonality_prior_scale | 1 – 15                    |
| holidays_prior_scale    | 1 – 20                    |
| seasonality_mode        | additive / multiplicative |

### Validation

* Rolling-window time-series cross-validation
* Optimization objective: **Minimize RMSE**
* 50 tuning iterations

---

## 4️ Final Optimized Model

The following hyperparameters achieved the best performance:

| Hyperparameter          | Best Value     |
| ----------------------- | -------------- |
| changepoint_prior_scale | 0.18           |
| seasonality_prior_scale | 10.5           |
| holidays_prior_scale    | 5.8            |
| seasonality_mode        | multiplicative |

### Component Analysis

* **Trend**: Steady business growth observed
* **Weekly Seasonality**: Demand peaks Fri–Sun
* **Holiday Effects**: Major spikes around Christmas & New Year

---

## 5️ Final Performance Comparison

| Metric | Baseline | Optimized  | Improvement |
| ------ | -------- | ---------- | ----------- |
| RMSE   | 142.83   | **118.57** | ↓ 17%       |
| MAE    | 97.25    | **79.41**  | ↓ 18%       |

The optimized model significantly outperformed the baseline.

---

## Conclusion

The project successfully demonstrated:

* Effective use of Prophet for business seasonal forecasting
* Significant performance gains through Bayesian optimization
* Meaningful interpretation of trend and seasonal components


