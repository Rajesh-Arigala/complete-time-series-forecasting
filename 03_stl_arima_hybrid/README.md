# 03 – STL Decomposition + ARIMA (Hybrid Time Series Model)

This notebook builds a **hybrid STL + ARIMA model** to forecast a daily time series with a strong yearly seasonal pattern.

## What this notebook shows

- Loading the prepared training and test splits (`train_timeseries.csv`, `test_timeseries.csv`)
- Applying **STL decomposition** with a yearly period (`period=365`) to split the series into:
  - **Trend**
  - **Seasonal component**
  - **Residual (remainder)**
- Fitting an **ARIMA(1,1,1)** model on the **residual component** instead of the raw series
- Forecasting the residuals for the test horizon
- Reconstructing the final forecast as:

  Final_Forecast = Trend + Season + ARIMA_Residual_Forecast

- Aligning the forecast with the test dates and evaluating using:
  - MAE
  - RMSE
  - R² score

- Visual comparison of:
  - Training data
  - Test data
  - STL + ARIMA forecast
    
- Residual diagnostics:
  - Residual time plot
  - ACF / PACF of residuals to check for remaining autocorrelation

## Key Results

- **R² ≈ 97%** on the test set  
- **MAE ≈ 0.41**, **RMSE ≈ 0.51** (on a series with values roughly between 0 and 15)
- Residuals appear as near white noise with no strong autocorrelation

## Why this notebook matters

This notebook demonstrates a **practical, production-style approach** for handling **long seasonal periods (365)**:

- Direct SARIMA with `m=365` is slow and unstable.
- STL handles large seasonality efficiently.
- ARIMA on the residuals captures remaining short-term dynamics.

This makes STL + ARIMA a strong **classical baseline** to compare against more advanced models like **NeuralProphet** or deep learning–based forecasters.
