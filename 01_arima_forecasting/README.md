# 01 – ARIMA Time Series Forecasting

This notebook builds a synthetic daily time series (trend + seasonality + noise) and applies **ARIMA** to model its trend and short-term autocorrelation.

---

## 📌 Objective
- Generate synthetic time-series data  
- Explore stationarity using ADF test and differencing  
- Use ACF/PACF to identify `(p, d, q)`  
- Fit ARIMA models  
- Evaluate performance on a hold-out test set  
- Inspect residuals to understand model limits

---

## 📂 Notebook Contents
1. **Data Generation**
   - Daily dates from 2018–2022  
   - Components: linear trend, sinusoidal seasonality, Gaussian noise  
   - Final target: `y = trend + seasonality + noise`

2. **Stationarity Check**
   - ADF test on raw series → non-stationary  
   - First differencing → stationary  
   - `y_diff` used for ACF/PACF analysis

3. **Model Selection**
   - ACF shows sharp cutoff at lag 1 → MA(1)  
   - PACF tails off → AR term not strong  
   - Candidate models:
     - `ARIMA(0,1,1)`
     - `ARIMA(1,1,1)`

4. **Model Fitting & Forecasting**
   - Fit on first 80% of data  
   - Forecast remaining 20%  
   - Visual comparison of forecast vs actual

5. **Evaluation Metrics**
   - **MAE**, **RMSE**, **R²**  
   - Both ARIMA models produce **flat forecasts** and **negative R²**

6. **Residual Diagnostics**
   - Residuals show a **clear seasonal wave**  
   - ACF/PACF confirm seasonal autocorrelation remaining  
   - Conclusion: ARIMA cannot capture strong seasonal patterns

---

##  Key Conclusion
ARIMA successfully models the **trend** and **short-term structure**,  
but **cannot** capture the **strong yearly sinusoidal seasonality** in the data.

This motivates the next notebook: **02_sarima_seasonality.ipynb**

---

## ▶ How to Run
```bash
jupyter notebook 01_arima_forecasting.ipynb
