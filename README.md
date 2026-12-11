# Crude Oil Price Modelling & Forecasting

**Time Series Analysis and Forecasting of Monthly Brent Crude Oil Prices (1960–2024)**

A quantitative time series modelling study analyzing over six decades of monthly Brent crude oil price data (`768+` observations from January 1960 to 2024) to address non-stationarity, volatility, and structural shifts, and to build reliable medium-term forecasting models.

## Dataset & Exploratory Analysis

- **Series:** Monthly Brent crude oil prices (USD/barrel), 1960–2024 (`768+` monthly observations).
- **Summary Statistics:** Mean `$34.23/bbl`, standard deviation `$32.52`, range `$1.21` to `$133.87`, right-skewed distribution (`skewness = 1.07`).
- **Time Series Characteristics:** Strong long-term upward trend and volatility driven by macroeconomic and geopolitical shocks, with negligible consistent seasonality.

## Methodology

- **Stationarity Testing:** Augmented Dickey-Fuller (ADF) test and ACF inspection confirmed non-stationarity in raw levels; first-order differencing (`d = 1`) stabilized the series (`ADF ≈ -19`).
- **Model Identification & Selection:** Used ACF and PACF plots of the differenced series to specify candidate `ARIMA` and `SARIMA` orders, comparing models via Akaike Information Criterion (AIC) and residual diagnostics.
- **Forecast Validation:** Evaluated out-of-sample predictive accuracy using Mean Absolute Percentage Error (MAPE).

## Key Results

- **`SARIMA(2,1,1)`** achieved the best balance of fit (lowest AIC) and clean residual diagnostics among tested specifications.
- Delivered an out-of-sample **MAPE of ~5.14%**, demonstrating solid medium-term forecasting performance despite historical commodity volatility.

## Tools Used

- **JMP** (Time Series Journal, ADF tests, ACF/PACF, ARIMA/SARIMA modelling)
- **Microsoft Excel** (Monthly price data, summary statistics)

## Repository Structure

```text
crude-oil-price-modelling/
├── analysis/
│   └── jmp/
│       └── MOBD Journal.jrn          # JMP time series analysis journal
├── data/
│   └── Crude Oil Prices.xlsx         # Monthly Brent crude oil prices (1960–2024)
└── report/
    ├── D9 - MOBD.docx                # Full project report
    └── D9 - MOBD (2).pdf             # Exported PDF report
```
