# Global Temperature Anomaly Forecasting
 
Statistical time series analysis and forecasting of global surface temperature anomalies (1850–2015), using the Berkeley Earth dataset to quantify and forecast long-term warming trends.
 
## Overview
 
This project analyzes 166 years of global land-and-ocean temperature data to answer one question: **is there a statistically significant warming trend, and where is it headed over the next decade?**
 
Four independent time series techniques are applied — OLS trend extraction, STL decomposition, the Mann-Kendall trend test, and ARIMA forecasting — all of which converge on the same conclusion: a statistically significant, accelerating warming trend of **+0.054°C per decade**.
 
## Objectives
 
- Quantify the warming trend using OLS regression and the Mann-Kendall test, with statistical significance
- Decompose the temperature signal into trend, seasonal, and residual components via STL
- Forecast global temperature anomalies 10 years ahead using ARIMA, with 95% confidence intervals
- Communicate results through an interactive Power BI dashboard
## Dataset
 
| | |
|---|---|
| **Source** | [Berkeley Earth](https://www.kaggle.com/) (via Kaggle) |
| **File** | `GlobalTemperatures.csv` |
| **Coverage** | January 1850 – December 2015 |
| **Frequency** | Monthly |
| **Observations** | 1,992 monthly rows (166 annual points after resampling) |
| **Key column** | `LandAndOceanAverageTemperature` |
| **Anomaly baseline** | 1951–1980 mean = 15.30°C |
 
### Preprocessing steps
 
1. Parse the `dt` string column into a `DatetimeIndex`
2. Select `LandAndOceanAverageTemperature` as the most complete global series
3. Drop 972 early rows missing ocean readings
4. Compute anomaly = value − 1951–1980 baseline mean (15.30°C)
5. Resample to annual means (166 annual points, used for ARIMA)
6. Export `monthly_temp_cleaned.csv` and `combined_history_forecast.csv` for Power BI
## Methodology
 
### Exploratory Data Analysis
12 visualisations covering the raw monthly series, annual anomaly bar chart, decade-by-decade boxplots, a year × month heatmap, pre/post-1980 KDE distributions, and ACF/PACF plots used to inform ARIMA parameters.
 
### Time Series Analysis
- **Trend extraction** — OLS linear regression on the annual series (N=166): slope +0.054°C/decade, R² = 0.741, p = 4.8×10⁻⁵⁰. A degree-2 polynomial fit confirms the warming is accelerating.
- **STL decomposition** — Seasonal-Trend decomposition using LOESS (period=12). Trend rises monotonically from −0.30°C (1900) to +0.84°C (2015); seasonal amplitude of 1.235°C std; residual std of only 0.100°C.
- **Mann-Kendall test** — Non-parametric trend test. Result: reject H₀ (p ≈ 0.00, τ = 0.681), with a Sen's slope estimate of +0.053°C/decade confirming the OLS result.
### ARIMA Forecasting
- **ADF test**: original series non-stationary (p=0.28); first-differenced series stationary (p<0.01) → d=1
- **Parameters**: p=1 (from PACF cutoff at lag 1), d=1 (from ADF), q=1 (from ACF pattern)
- **Model**: ARIMA(1,1,1) with a deterministic time-trend drift term, trained on 166 annual observations
- **Diagnostics**: Ljung-Box p=0.49, Jarque-Bera p=0.68, Heteroskedasticity p=0.85 — residuals behave as white noise
- **Forecast**: 10-year projection (2016–2025) with 95% confidence intervals; 2025 anomaly projected at 0.68°C, 95% CI [0.39, 0.97]
### Power BI Dashboard
An interactive dashboard combining historical data and the ARIMA forecast:
- **8 visuals**: line chart, column chart, area chart, gauge, table, and 4 KPI cards
- **2 slicers**: year range (1850–2025), type selector (Historical/Forecast)
- **Custom DAX measures**: Average Historical Anomaly, Final Year Forecast, Warming Rate, CI Width, Anomaly Status
- **Conditional formatting**: red/blue anomaly coloring via DAX rules
- **Advanced features**: gauge visual referencing the Paris Agreement 1.5°C target, trend line overlay, cross-filtering across visuals
## Key Findings
 
| Metric | Result |
|---|---|
| Warming rate (OLS) | +0.054°C per decade (R² = 0.741, p = 4.8×10⁻⁵⁰) |
| Kendall's Tau | 0.681 (Mann-Kendall, p ≈ 0.00) |
| Total rise, STL trend (1900→2015) | −0.30°C → +0.84°C (+1.14°C) |
| ARIMA forecast, 2025 anomaly | 0.68°C, 95% CI [0.39, 0.97] |
 
All four methods independently confirm a statistically significant and accelerating warming trend. The 2025 forecast sits below the 1.5°C Paris Agreement threshold, but the trajectory points toward continued acceleration.
 
### Limitations & Future Work
ARIMA is a linear model and cannot capture the non-linear acceleration visible in the polynomial trend fit. Future work could explore SARIMA for explicit seasonal modelling, or LSTM neural networks for non-linear multi-step forecasting.
 
## Repository Structure
 
```
.
├── code/
│   ├── global_temperature_analysis.ipynb   # Main analysis notebook (EDA, STL, Mann-Kendall, ARIMA)
│   ├── figures/                            # 12 exported figures from the notebook
│   └── dashboard/                          # Power BI dashboard (.pbix)
├── DSAI3301_Presentation.pptx              # Project presentation slides
└── README.md
```
 
> Note: rename the subfolders above (`figures/`, `dashboard/`) to match your actual folder names before pushing.
 
## Tech Stack
 
- **Python** — pandas, numpy, matplotlib/seaborn, statsmodels (STL, ARIMA, ADF), pymannkendall
- **Power BI** — DAX measures, interactive slicers and cross-filtering
- **Jupyter Notebook**
## Getting Started
 
1. Clone the repository
```bash
   git clone https://github.com/<your-username>/global-temperature-anomaly-forecasting.git
```
2. Install dependencies
```bash
   pip install pandas numpy matplotlib seaborn statsmodels pymannkendall
```
3. Open `code/global_temperature_analysis.ipynb` in Jupyter to reproduce the analysis
4. Open the `.pbix` file in Power BI Desktop to explore the interactive dashboard
## Author
 
**Zahra Alwaili**
DSAI3301 — Time Series Analysis Project
 
## License
 
This project is available under the MIT License. See `LICENSE` for details.
