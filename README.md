# Solar Radiation Prediction 

A machine learning project that analyzes weather conditions and predicts **solar radiation (W/m²)** using a **Random Forest Regressor**.

## Project Overview

The project explores relationships between solar radiation and weather variables such as:

* Temperature
* Humidity
* Pressure
* Wind Speed
* Hour of the day

It includes exploratory data analysis, visualization, weather-pattern analysis, and machine learning prediction.

## Analysis & Visualizations

* Temperature vs. Radiation regression plot
* Average Radiation by Hour
* October radiation time-series analysis
* Clear vs. cloudy day comparison
* Daily radiation volatility
* Weather-variable correlation matrix
* Solar radiation distribution
* Actual vs. predicted radiation

## Machine Learning

**Model:** Random Forest Regressor

**Features:**
`Temperature`, `Humidity`, `Pressure`, `Speed`, `Hour`

**Target:**
`Radiation`

**Evaluation metrics:**

* R² Score
* RMSE

The dataset is split into **80% training** and **20% testing** data.

## Technologies

Python · NumPy · Pandas · Matplotlib · Seaborn · Scikit-learn

## Dataset

The project uses `SolarPrediction.csv`, containing weather measurements and corresponding solar radiation values.

## Custom Prediction

The trained model can also estimate solar radiation for user-defined weather conditions such as temperature, humidity, pressure, wind speed, and time of day.

## Objective

To demonstrate how **data analysis and machine learning can be used to understand and predict solar radiation from weather conditions**.

