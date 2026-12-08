# Air Quality Analysis and PM2.5 Prediction in Algeria

**IDASM Bootcamp — Final Project**

Exploratory Data Analysis, Machine Learning, and Interactive Visualization

## Project Overview

This project presents an end-to-end data analytics and machine learning workflow focused on analyzing PM2.5 air pollution levels across Algeria.

The dataset contains **10,000 air quality observations** collected from **120 monitoring stations across 12 Algerian cities**.

The project combines data exploration, preprocessing, statistical analysis, predictive modeling, model evaluation, and interactive visualization using Microsoft Power BI.

## Project Objectives

- Explore and understand air quality data.
- Assess data quality and handle missing values.
- Investigate relationships between PM2.5 and environmental indicators.
- Develop a machine learning regression model.
- Evaluate model generalization to unseen monitoring stations.
- Analyze prediction errors, particularly for extreme pollution observations.
- Develop an interactive Power BI dashboard.

## Dataset

The project uses two datasets:

- `environment_air_quality (6).csv` — Air quality observations and environmental variables.
- `stations (1) (4).csv` — Monitoring station information and geographical metadata.

### Dataset Summary

| Characteristic | Value |
|---|---:|
| Observations | 10,000 |
| Monitoring stations | 120 |
| Cities | 12 |
| Input features | 8 |
| Target variable | PM2.5 |

### Main Features

- Traffic volume
- Population density
- NO2 concentration
- Industrial activity index
- Wind speed
- Relative humidity
- Green coverage
- Temperature

**Target:** PM2.5 concentration (µg/m³).

## Methodology

The project follows these main stages:

1. Data loading and integration using Pandas.
2. Exploratory Data Analysis (EDA).
3. Missing-value treatment using median imputation.
4. Outlier investigation using the IQR method.
5. Feature selection and preprocessing.
6. Station-based train-test splitting.
7. Model development and comparison.
8. GroupKFold cross-validation.
9. Performance analysis.
10. Power BI dashboard development.

## Machine Learning

The following models were evaluated:

- Dummy Regressor
- Linear Regression
- Random Forest Regressor
- HistGradientBoosting Regressor

Linear Regression was selected as the final model based on its GroupKFold cross-validation performance.

### Final Model Results

Evaluation on the held-out test set:

| Metric | Result |
|---|---:|
| MAE | 5.206 µg/m³ |
| RMSE | 18.52 µg/m³ |
| R² | 0.235 |

The test set contained 2,025 observations from 24 monitoring stations not included in training.

### Important Finding

The model performed better on typical observations than on extreme pollution cases. It substantially underestimated the high-pollution observations in the test set.

Therefore, the model should be considered an exploratory predictive baseline rather than an operational forecasting system.

## Power BI Dashboard

The Power BI dashboard was completed and validated, providing interactive visualizations for air quality analysis and model performance evaluation.

- **Air Quality Overview:** Key indicators, PM2.5 distribution, city comparisons, and station-level analysis.
- **Model Performance:** Actual versus predicted values, model evaluation indicators, and residual analysis.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Microsoft Excel
- Microsoft Power BI

## Repository Structure

```text
Air_Quality_Analysis_Algeria/
│
├── data/
│   ├── environment_air_quality (6).csv
│   ├── stations (1) (4).csv
│   └── Air_Quality_Dashboard_Data.xlsx
│
├── notebooks/
│   └── Air_Quality_Analysis.ipynb
│
├── dashboard/
│   └── Air_Quality_Analysis_Dashboard.pbix
│
├── report/
│   └── Air_Quality_Final_Report.pdf
│
└── README.md
```

## Project Deliverables

- Processed analytical dataset.
- Exploratory data analysis.
- Machine learning workflow and evaluation.
- Excel workbook for dashboard development.
- Power BI dashboard project.
- Final project report.

## Limitations

The dataset does not specify the observation period or measurement frequency. The available features also do not cover every factor that may influence air pollution.

The limited number of extreme pollution observations affects the model's ability to predict unusually high concentrations.

The results are exploratory and should not replace official air quality monitoring or regulatory assessments.

## Author

**Hamlaoui Hani**

IDASM Bootcamp — Data Analytics & Machine Learning

**Submission Date:** 8 December 2026
