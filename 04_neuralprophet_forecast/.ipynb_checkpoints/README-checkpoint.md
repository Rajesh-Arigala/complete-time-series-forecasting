# 04_neuralprophet – Time Series Forecasting with NeuralProphet

This notebook uses **NeuralProphet** (PyTorch-based extension of Facebook Prophet) to model daily time series with a strong yearly seasonal pattern.

## Objectives

- Use NeuralProphet for trend + seasonality forecasting  
- Compare against classical models (ARIMA, SARIMA, STL+ARIMA)  
- Evaluate forecast accuracy on a held-out test set  

## Data

- Synthetic daily data from **2018-01-01 to 2022-12-31**
- Columns:
  - `ds` – date (daily frequency)
  - `y` – target time-series value

Train / test split:
- Train: first 80% of dates  
- Test: last 20% (366 days)

## Modeling Approach

- Model: `NeuralProphet` with:
  - Automatic trend + seasonality
  - Daily frequency (`freq="D"`)
- Training:
  - Global normalization (single series)
  - Auto batch size and epochs (≈100 epochs)
- Optional: baseline **Prophet** or classical models used for comparison.

## Evaluation

On the test set (`y_true` vs `yhat1`):

- **MAE** ≈ `0.8343`  
- **RMSE** ≈ `1.0364`  
- **R²** ≈ `89.5754%`  


## Plots

The notebook includes:

- Actual vs forecasted values (NeuralProphet)  
- Training metrics over epochs (MAE / RMSE / loss)  
- Optional seasonal/trend component plots (if Plotly is installed)

This notebook is part of the **Time Series Forecasting** project bundle:
1. `01_arima_forecasting.ipynb`
2. `02_sarima_seasonality.ipynb`
3. `03_stl_arima_hybrid.ipynb`
4. `04_neuralprophet.ipynb`
5. `05_model_comparison.ipynb` (planned)
