# Wastewater-Blower-ML-Forecasting
Waste water treament plants can be energy intensive. This studies aims to determine the main source of energy usage
# Wastewater Treatment Plant Blower Current & Weather Forecasting
End-to-end time-series analysis and machine learning pipeline evaluating the impact of meteorological conditions and operational schedules on wastewater aeration blower energy consumption (AC current draw).

## Project Overview
Aeration blowers account for a significant share of a wastewater treatment plant's electricity demand. This project ingests raw industrial sensor logs, enriches them with external weather telemetry, engineers temporal/lag features, and benchmarks statistical, ensemble, and deep learning forecasting models.

## Data Pipeline
1. **Sensor Ingestion & Cleaning:** Parsed raw hardware logger telemetry (`Asare_WW_1.csv`), handled malformed lines, standardized timestamps (`America/New_York`), and resampled high-frequency (1-second) readings into 5-minute intervals.
2. **Weather Enrichment:** Queried historical meteorological data (temperature, relative humidity, dewpoint, precipitation, wind speed, sea-level pressure) via the **Open-Meteo Archive API** and interpolated hourly readings to align with 5-minute telemetry.
3. **Synthetic Data Validation:** Because the initial field recording spanned ~21 hours with zero precipitation, a 1-month (8,652-point) synthetic dataset was engineered with realistic physical constraints—including storm inflow spikes, diurnal usage curves, and weekday/weekend industrial shifts—to validate the modeling pipeline under diverse weather regimes.

## Methodology & Models
* **Feature Engineering:** Cyclical hour encodings (`sin`/`cos`), operational ON/OFF state classification, Z-score anomaly detection, lagged current values, and rolling window statistics.
* **Feature Selection:** Correlation heatmaps and Mutual Information regression.
* **Models Benchmarked:**
  * **SARIMA** (`statsmodels`) – Seasonal autoregressive baseline
  * **Random Forest Regressor** (`scikit-learn`) – Non-linear feature-driven forecasting
  * **LSTM** (`TensorFlow`/`Keras`) – Sequence-based deep learning

## Key Findings
* **Limited Real Data (~21 hrs, dry weather):** Random Forest achieved the lowest MAE (**5.53 Amps**), outperforming SARIMA (5.93 Amps) and LSTM (14.05 Amps), which require longer historical windows.
* **Synthetic Validation (30 days with storm events):** Captured strong positive correlation between precipitation and blower current ($\rho = 0.63$) and clear weekday vs. weekend load drops, demonstrating how the pipeline scales once multi-week plant logs are collected.

## Tech Stack
* **Data Wrangling & API:** `pandas`, `numpy`, `requests` (Open-Meteo API)
* **Machine Learning & Stats:** `scikit-learn`, `statsmodels`, `tensorflow` / `keras`, `scipy`
* **Visualization:** `matplotlib`, `seaborn`
