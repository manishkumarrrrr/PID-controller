# Solar Radiation Prediction

A machine learning project that analyzes weather conditions and predicts **solar radiation (W/m²)** using a **Random Forest Regressor**.

**Key finding:** Temperature and hour of day are the strongest predictors of solar radiation, and the model explains about 90% of variance on a standard train/test split (R² = 0.903) — though 5-fold cross-validation suggests the "true" generalization performance is closer to R² = 0.755, likely due to temporal leakage between nearby time-series readings (see [Results](#results) below).

![Actual vs Predicted Solar Radiation](images/actual_vs_predicted.png)

## Project Overview

The project explores relationships between solar radiation and weather variables:

- Temperature
- Humidity
- Pressure
- Wind Speed
- Hour of the day

It includes exploratory data analysis, visualization, weather-pattern analysis, and machine learning prediction.

## Analysis & Visualizations

- Temperature vs. Radiation regression plot
- Average Radiation by Hour
- October radiation time-series analysis
- Clear vs. cloudy day comparison
- Daily radiation volatility ranking
- Weather-variable correlation matrix
- Solar radiation distribution
- Actual vs. predicted radiation

## Machine Learning

**Model:** Random Forest Regressor (`n_estimators=100`)

**Features:** `Temperature`, `Humidity`, `Pressure`, `Speed`, `Hour`

**Target:** `Radiation`

**Split:** 80% training / 20% testing, plus 5-fold cross-validation

## Results

| Metric | Score |
|---|---|
| R² (train/test split) | 0.903 |
| RMSE (train/test split) | 98.24 W/m² |
| R² (5-fold cross-validation, mean) | 0.755 (± 0.159) |

The gap between the single-split R² and the cross-validated R² is worth noting rather than hiding: this is time-series weather data, and a random 80/20 split lets nearby-in-time readings leak between train and test, inflating the single-split score. The cross-validated result is the more honest estimate of real-world performance. A time-based split (train on earlier months, test on later ones) would likely narrow this gap further — a natural next step for this project.

**Feature importance:** `Temperature` and `Hour` were the two most influential predictors, which lines up with physical intuition — solar radiation is fundamentally driven by how high the sun is (time of day) and how much energy has built up (temperature).

**Clear vs. cloudy days:** the clear-day example showed a smooth radiation curve, while the cloudy-day example was noticeably more volatile — consistent with the volatility-score ranking used to flag likely clear/cloudy days across the month.

## Technologies

Python · NumPy · Pandas · Matplotlib · Seaborn · Scikit-learn

## Dataset

The project uses `SolarPrediction.csv`, containing weather measurements (temperature, humidity, pressure, wind speed, time) and corresponding solar radiation values.

*Source: https://www.kaggle.com/datasets/dronio/SolarEnergy?resource=download *

## How to Run

1. Clone this repository
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Place `SolarPrediction.csv` in the project folder (update the file path in the first cell if needed)
4. Open `solar_radiation_analysis.ipynb` in Jupyter or Google Colab and run all cells

## Custom Prediction

The trained model can also estimate solar radiation for user-defined weather conditions — pass in temperature, humidity, pressure, wind speed, and hour of day, and the model returns a predicted radiation value.

## Limitations & Next Steps

- Trained on data from a single weather station over a limited time period, so results may not generalize elsewhere
- `Hour` is used as a raw 0–23 integer rather than a cyclical encoding (sin/cos), a known limitation for capturing the wraparound between hour 23 and hour 0
- No systematic outlier removal was applied
- Next step: evaluate with a time-based (rather than random) train/test split to get a cleaner read on real-world generalization, and try Gradient Boosting/XGBoost for comparison

## Objective

To demonstrate how data analysis and machine learning can be used to understand and predict solar radiation from weather conditions.

