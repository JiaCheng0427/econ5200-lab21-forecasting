# Forecasting CPI and Market Volatility

## Objective

The goal of this lab is to improve CPI forecasts, study market volatility, and compare forecasting models.

## Methodology

- I corrected the ADF decision and used first differencing for CPI.
- I removed start-up residuals before running the Ljung-Box test.
- I added a seasonal part to the ARIMA model to capture monthly CPI patterns.
- I fitted a GARCH(1,1) model to daily S&P 500 returns.
- I used an expanding-window backtest to compare three forecasting models.
- I tested the functions in the `forecast_evaluation.py` module.

## Key Findings

- The repaired SARIMA model captures monthly seasonal patterns better than the original model.
- The Ljung-Box p-values are 0.0144 and 0.0183, so some residual autocorrelation remains.
- The half-life of a volatility shock is 39.5 trading days.
- The mean MASE is 1.6324 for seasonal naive, 0.6178 for ARIMA, and 0.4719 for SARIMA.
- SARIMA has the lowest mean MASE and wins in 8 out of 11 forecast origins.
- All three models perform worst at the June 2021 forecast origin.
