# Delhi Air Quality Prediction

## Project overview
This project analyses daily air-quality and weather data for Delhi and Coimbatore and compares a persistence baseline with a Linear Regression model for next-day PM2.5 prediction.

## Files
- `Delhi_Air_Quality_Prediction_Completed.ipynb` — executed Jupyter notebook containing data preparation, analysis, visualisations, model evaluation, forecasts, and limitations.
- `Delhi_Air_Quality_Final_Model_Card.pdf` — summary of the model, evaluation results, forecasts, and limitations.
- `Delhi_Air_Quality_Final_Performance.png` — comparison chart of baseline and Linear Regression MAE.

## Dataset
The notebook uses daily air-quality and weather CSV files hosted on Hugging Face:
- `air_quality_daily.csv`
- `weather_daily.csv`

The analysis focuses on Delhi and Coimbatore. The dataset values are modelled data and should not be described as CPCB ground-station observations.

## Method
The target is next-day PM2.5 (`pm2_5_mean`). The persistence baseline uses today's PM2.5 as tomorrow's estimate. Linear Regression uses current PM2.5, maximum wind speed, mean temperature, and mean relative humidity.

## Evaluation
The notebook evaluates the models on the latest 60 eligible observations for each city, using chronological splitting.

| City | Test observations | Baseline MAE | Linear Regression MAE | Baseline RMSE | Linear Regression RMSE |
|---|---:|---:|---:|---:|---:|
| Delhi | 60 | 21.09 | 19.89 | 28.13 | 25.69 |
| Coimbatore | 60 | 5.53 | 5.33 | 7.73 | 7.37 |

## Forecasts in the notebook
For 11 December 2026:
- Delhi: 75.53 µg/m³
- Coimbatore: 25.64 µg/m³

These are model predictions, not official AQI values or CPCB measurements.

## Limitations
- The modelled dataset is not a substitute for official CPCB station observations.
- A numerical CPCB comparison was not completed because no matched station observation was entered.
- The evaluation sample is limited and does not establish performance across all seasons or future periods.
- Predictions should not be used as medical advice or as a replacement for official air-quality advisories.
