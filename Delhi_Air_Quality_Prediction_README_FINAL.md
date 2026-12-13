# Delhi Air Quality Prediction

## Project overview
This project analyses daily air-quality and weather data for Delhi and Coimbatore and compares a persistence baseline with a Linear Regression model for next-day PM2.5 prediction. This README describes the revised OfEd Brief 3 evaluation.

## Files
- [Delhi_Air_Quality_Prediction_.ipynb](Delhi_Air_Quality_Prediction_.ipynb) — executed notebook containing data preparation, analysis, visualisations, model evaluation, forecasts, and limitations.
- [Delhi_Air_Quality_Model_Card_.pdf](Delhi_Air_Quality_Model_Card_.pdf) — summary of the model, evaluation results, forecasts, and limitations.
- [Delhi_Air_Quality_Performance.png](Delhi_Air_Quality_Performance.png) — comparison chart of baseline and Linear Regression MAE.

## Dataset
The notebook uses daily CSV files hosted on Hugging Face: `air_quality_daily.csv` and `weather_daily.csv`. They are joined on `date` and `city`. The analysis focuses on Delhi and Coimbatore. Source values are modelled/reanalysis data, not CPCB ground-station observations.

## Method
The target is next-day PM2.5 (`pm2_5_mean`). The persistence baseline uses today's PM2.5 as tomorrow's estimate. Linear Regression uses current PM2.5, maximum wind speed at 10 m, mean temperature at 2 m, and mean relative humidity at 2 m.

## Evaluation — Latest 60-Observation Results
The notebook evaluates each city on its latest 60 eligible observations using chronological splitting.

| City | Test observations | Baseline MAE | Linear Regression MAE | Baseline RMSE | Linear Regression RMSE |
|---|---:|---:|---:|---:|---:|
| Delhi | 60 | 21.09 | 19.89 | 28.13 | 25.69 |
| Coimbatore | 60 | 5.53 | 5.33 | 7.73 | 7.37 |

Linear Regression has lower MAE and RMSE than the persistence baseline in both test sets. This is a modest improvement on a limited evaluation sample, not proof of performance across all seasons or future periods.

## Modelled forecast recorded in the notebook
The executed notebook forecast is for **11 December 2026**, based on data through **10 December 2026**:
- Delhi: **75.53 µg/m³**
- Coimbatore: **25.64 µg/m³**

These are historical notebook outputs, not current forecasts, official AQI values, or CPCB readings.

## Dataset Attribution and License
This project uses an adapted subset of **India Daily Weather & Air Quality (Auto-Updated)** by [AkshayKarthickMS007](https://www.kaggle.com/akshaykarthickms007).

- **Original dataset:** [India Daily Weather & Air Quality — Kaggle](https://www.kaggle.com/datasets/akshaykarthickms007/india-daily-weather-and-air-quality)
- **License:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

### Original data attribution
As requested by the dataset creator:
- Weather data by [Open-Meteo](https://open-meteo.com/), with ERA5 from the [Copernicus Climate Change Service](https://climate.copernicus.eu/).
- Air-quality data by [Open-Meteo](https://open-meteo.com/) and the [Copernicus Atmosphere Monitoring Service (CAMS)](https://atmosphere.copernicus.eu/).
- Indian AQI calculation and dataset by [AkshayKarthick](https://huggingface.co/AkshayKarthick).

Additional source documentation:
- [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api)
- [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api)
- [Dataset data pipeline](https://github.com/AkshayKarthickMS/india-weather-air-quality)

### Modifications made
The daily weather and air-quality tables were cleaned, joined by date and city, and filtered to Delhi and Coimbatore for the October–November 2026 exploratory analysis. A next-day PM2.5 target was created within each city's time series. A persistence baseline was compared with Linear Regression. These project-specific transformations and model outputs are not part of the original dataset.

This is an independent educational project. The dataset creator and data providers do not endorse or sponsor it.

### Data limitations
The source dataset uses model and reanalysis data rather than direct monitoring-station measurements. Its creator notes that local pollution conditions may not be fully represented, recent values can be provisional, and modelled ozone can be elevated over India. Model outputs are estimates, not official CPCB station observations, official AQI values, or public-health alerts. Consult official local monitoring and advisories for current conditions.

## Responsible-use statement
This prototype is intended for educational analysis. It should not be used as the sole basis for medical advice, emergency alerts, school closures, regulatory enforcement, or government policy. No matched CPCB station-level PM2.5 comparison was completed; this remains a documented limitation rather than substituting an AQI value.
