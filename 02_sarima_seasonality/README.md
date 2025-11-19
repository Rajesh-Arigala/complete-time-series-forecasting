# 02 – SARIMA Seasonality Modeling

This notebook applies **SARIMA (Seasonal ARIMA)** to model synthetic daily time-series data with a strong yearly seasonal pattern.

---

## 1. Objective

- Start from the ARIMA baseline (from `01_arima_forecasting.ipynb`)
- Add **seasonal components** using SARIMA
- Check if SARIMA can learn the sinusoidal yearly pattern
- Evaluate and compare against ARIMA

---

## 2. Data & Setup

- Data: Daily dates from **2018-01-01 to 2022-12-31**
- Columns:
  - `ds` – date
  - `y` – value (trend + yearly seasonality + noise)
  - `y_diff` – first difference of `y` (used for stationarity)
- Files loaded:
  - `df_timeseries.csv`
  - `train_timeseries.csv`
  - `test_timeseries.csv`

Train/test split:
- Train: first 80% (1460 days)
- Test: last 20% (366 days)

---

## 3. Why ARIMA Was Not Enough

In `01_arima_forecasting.ipynb`:

- Models: `ARIMA(0,1,1)` and `ARIMA(1,1,1)`
- Captured:
  - Trend  
  - Short-term autocorrelation  
- Failed on:
  - **Strong yearly sinusoidal seasonality**
  - Forecasts were almost flat
  - Residuals clearly showed a repeating seasonal wave
  - Metrics: high MAE/RMSE, negative R²

Conclusion: **ARIMA cannot learn this strong seasonal pattern.**

---

## 4. SARIMA Experiments

### 4.1 SARIMA with Yearly Seasonality (m = 365)

- Model: `SARIMAX(1,1,1) x (1,1,1, 365)`
- Status:
  - Very slow to converge
  - Hit computational limits / long runtime
  - Not practical for this notebook demo

So this experiment is **documented but interrupted** due to performance.

---

### 4.2 SARIMA with Weekly Seasonality (m = 7)

- Model: `SARIMAX(1,1,1) x (1,1,1, 7)`
- Fitted successfully (`L-BFGS-B` optimizer)
- Key output:
  - Non-seasonal AR/MA terms significant
  - Seasonal terms (`ar.S.L7`, `ma.S.L7`) not clearly significant
- Metrics:
  - `SARIMA MAE` ≈ **3.19**
  - `SARIMA RMSE` ≈ **13.03**
  - `SARIMA R²`  < 0 (poor fit)

Forecast vs actual:
- Forecast line is relatively smooth / biased
- True test data still shows **large-amplitude yearly oscillations**

Residuals:
- Residual plots and ACF/PACF still show **clear seasonal structure**
- Residuals look like a sine wave → seasonality not removed

Conclusion for this model:
> SARIMA(1,1,1)(1,1,1, 7) **fails to capture the yearly sinusoidal seasonality** because `m=7` is not aligned with the true seasonal period (~365).

---

## 5. Takeaways

- SARIMA needs the **correct seasonal period (m)** to work well.
- `m = 365` is theoretically correct but **computationally heavy** on this setup.
- `m = 7` is computationally easy but **structurally wrong** for yearly seasonality.
- Even though diagnostics (like Ljung-Box p-value) may look okay,  
  the **forecast + residual plots** prove the model is not capturing the true pattern.

---

## 6. Next Steps (Planned in Later Notebooks)

This notebook intentionally ends with a **“failed” SARIMA attempt** to motivate more flexible approaches:

- **STL Decomposition + ARIMA on residuals**
- **NeuralProphet** for richer, learned seasonality
- Model comparison: ARIMA vs SARIMA vs STL+ARIMA vs NeuralProphet

---

## 7. How to Run

```bash
# In the same folder as the CSV files
jupyter notebook 02_sarima_seasonality.ipynb
