# Delhi Air Quality Prediction

## Project overview
This project analyses daily air-quality and weather data for Delhi and Coimbatore and compares a persistence baseline with a Linear Regression model for next-day PM2.5 prediction. This README describes the revised OfEd Brief 3 evaluation.

## Files
- [Delhi_Air_Quality_Prediction_.ipynb](Delhi_Air_Quality_Prediction_.ipynb) — executed Jupyter notebook containing data preparation, analysis, visualisations, model evaluation, forecasts, and limitations.
- [Delhi_Air_Quality_Model_Card_.pdf](Delhi_Air_Quality_Model_Card_.pdf) — summary of the model, evaluation results, forecasts, and limitations.
- [Delhi_Air_Quality_Performance.png](Delhi_Air_Quality_Performance.png) — comparison chart of baseline and Linear Regression MAE.

## Dataset
The notebook uses daily air-quality and weather CSV files hosted on Hugging Face:
- `air_quality_daily.csv`
- `weather_daily.csv`

The two datasets are joined on `date` and `city`. The analysis focuses on Delhi and Coimbatore. The dataset values are modelled data and should not be described as CPCB ground-station observations.

## Method
The target is next-day PM2.5 (`pm2_5_mean`). The persistence baseline uses today's PM2.5 as tomorrow's estimate. Linear Regression uses the following four input features:
- `pm2_5_mean` — current PM2.5 mean
- `wind_speed_10m_max` — maximum wind speed at 10 m
- `temperature_2m_mean` — mean temperature at 2 m
- `relative_humidity_2m_mean` — mean relative humidity at 2 m

## Evaluation — Latest 60-Observation Results
The notebook evaluates the models on the latest 60 eligible observations for each city, using chronological splitting.

| City | Test observations | Baseline MAE | Linear Regression MAE | Baseline RMSE | Linear Regression RMSE |
|---|---:|---:|---:|---:|---:|
| Delhi | 60 | 21.09 | 19.89 | 28.13 | 25.69 |
| Coimbatore | 60 | 5.53 | 5.33 | 7.73 | 7.37 |

## Modelled Forecasts
For 11 December 2026:
- Delhi: 75.53 µg/m³
- Coimbatore: 25.64 µg/m³

These are modelled forecasts, not official AQI values or CPCB readings.

## Limitations
- The modelled dataset is not a substitute for official CPCB station observations.
- No matched CPCB station comparison was completed.
- The evaluation sample is limited and does not establish performance across all seasons or future periods.
- Predictions should not be used as medical advice or as a replacement for official air-quality advisories.
