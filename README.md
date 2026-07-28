# Regression-Analysis

# Time Series Revenue Forecasting — OLS with Seasonal Dummy Variables

**Course:** AFM 244 — Data Analytics | University of Waterloo  
**Tools:** Python · pandas · statsmodels · matplotlib · NumPy

---

## Overview

This notebook builds OLS regression models to forecast quarterly revenue for public companies using time trend variables and seasonal dummy variables. The core idea: time series forecasting treats *time itself* as an independent variable, then layered seasonal effects capture predictable intra-year patterns.

Two companies are modelled:

- **Apple (AAPL)** — walkthrough: single dummy for Q1 iPhone release cycle
- **Target (TGT)** — quiz application: dual dummies for holiday and back-to-school seasons

---

## Methodology

### 1. Data Preparation
- Load quarterly sales data (`qSales_2024.csv`) and filter by ticker
- Convert `datadate` to `datetime` — required for correct time-series ordering
- Create a sequential `time` variable (1, 2, 3 … n) representing each quarter

### 2. Visualization
- Plot actual revenue over time before modelling to identify trend and seasonality visually

### 3. Feature Engineering
- **Dummy variables** — binary flags for seasonal quarters (e.g., `holiday_DV = 1` when `fqtr == 4`)
- **Interaction terms** — `time × dummy` allows the seasonal premium to grow proportionally with the overall revenue trend

### 4. Train / Test Split
- 75% of observations used for training, 25% held out for out-of-sample testing

### 5. OLS Estimation & Forecasting
- `statsmodels.OLS` fits the model on training data
- `model.get_prediction().summary_frame(alpha=0.2)` generates point forecasts with 80% prediction intervals
- Synthetic future data can substitute for the test set to forecast periods beyond the dataset

### 6. Model Assessment
- Mean Absolute Percentage Error (MAPE) computed on the test set
- Actual vs. predicted revenue plotted to diagnose systematic misfit

---

## Target (TGT) — Quiz Model

**Equation:**

```
TGT Revenue = 9,372.70
            + 136.25 × time
            + 4,104.75 × holiday_DV
            + 14.17   × holiday_interaction
            + 312.38  × back_to_school_DV
            − 4.46    × bts_interaction
```

| Feature | Interpretation |
|---|---|
| `time` | Baseline growth of ~$136M per quarter |
| `holiday_DV` | Holiday quarter (Q4) carries a structural ~$4,105M premium |
| `holiday_interaction` | That premium grows ~$14M per quarter as the business scales |
| `back_to_school_DV` | Q3 adds a secondary ~$312M lift |
| `bts_interaction` | Back-to-school premium is roughly flat over time (−$4.46/qtr) |

**R² ≈ 0.897 | Test MAPE ≈ 12%**

The model explains ~90% of revenue variation. The 12% MAPE on the 24-quarter test window reflects pandemic-era demand shocks (2020–2021) that fall outside the model's seasonal structure.

---

## Key Concepts Demonstrated

- Time series OLS regression
- Dummy variable construction and interpretation
- Interaction terms (slope shifters)
- Train/test splitting for time series
- Confidence and prediction intervals via `statsmodels`
- Out-of-sample forecasting with synthetic data
- Model evaluation with MAPE

---

## Files

| File | Description |
|---|---|
| `AFM244_Week11_Quiz.ipynb` | Main notebook — Apple walkthrough + Target quiz |
| `qSales_2024.csv` | Quarterly sales data (AAPL, TGT, and others) |
| `synthetic_data.csv` | Future quarters for out-of-sample Apple forecast |

---

## Deliverable

The notebook concludes with a professional memo addressed to a hypothetical client (Chapman Wealth Management), translating the regression output into investment-relevant language — seasonal adjustment guidance, pandemic-era caveats, and a recommendation for a rolling forecast dashboard.
