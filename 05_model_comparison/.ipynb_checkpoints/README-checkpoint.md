# 📊 Time-Series Forecasting: Model Comparison

This notebook compares four different forecasting models on the same synthetic daily time-series dataset containing **trend + yearly seasonality + noise**.  
It brings together the outputs of the previous notebooks:

- **01_ARIMA_Forecasting**
- **02_SARIMA_Seasonality**
- **03_STL_ARIMA_Hybrid**
- **04_NeuralProphet**

The goal is to evaluate all models side-by-side and identify which one performs best.

---

##  Models Compared

| Model             | Handles Trend? | Handles Large Seasonality (365)? |          Type           |
|-------|----------------            |----------------------------------|-------------------------|
| ARIMA         |       ✔️       |                ❌                 Statistical             |
| SARIMA        |       ✔️       |            Weak / Slow           | Statistical (Seasonal)  |
| STL + ARIMA   |       ✔️       |           ✔️ (Excellent)         | Hybrid decomposition    |
| NeuralProphet |       ✔️       |                ✔️                | Neural forecasting      |

---

## 📈 Performance Metrics

Metrics computed for all models:

- **MAE** (Mean Absolute Error)  
- **RMSE** (Root Mean Square Error)  
- **R² Score**

STL + ARIMA and NeuralProphet perform the best, while ARIMA and SARIMA struggle due to seasonal complexity.

---

## 🖼️ Visual Comparison

This notebook includes:

- Forecast overlay plots  
- Error plots  
- Residual visualizations  
- Model-by-model comparison  

These show clearly how each model tracks the seasonal curve.

---

## 🏆 Summary of Findings

### ✔️ **Best statistical model**  
**STL + ARIMA Hybrid**  
- MAE ≈ 0.40  
- RMSE ≈ 0.51  
- R² ≈ **97%**  
- Perfectly captures trend + seasonality

### ✔️ **Best neural model**  
**NeuralProphet**  
- R² ≈ **90%**  
- Good seasonality learning  
- Slightly higher error than STL

### ❌ ARIMA  
Flat forecasts, fails to model seasonality.

### ❌ SARIMA  
Weekly seasonality is incorrect → inaccurate forecasts.

---

## 📂 Saved Outputs

This notebook saves:

- `comparison_metrics.csv` – all model metrics  
- `comparison_forecasts.csv` – side-by-side final forecasts  

---

## 📘 Requirements

- Python 3.10+
- pandas  
- numpy  
- statsmodels  
- scikit-learn  
- neuralprophet (for the NeuralProphet notebook)  
- matplotlib  

---

## 📄 Purpose

This notebook completes the full time-series project pipeline by:

- Bringing all models together  
- Comparing them in one place  
- Identifying the best forecasting approach  
- Providing clean outputs for production use  

---
