# A comparative study of construction cost index forecasting using statistical and machine learning techniques, evaluating model performance and forecasting accuracy.

## 📌 Project Overview

This project presents a comparative study of statistical and machine learning techniques for forecasting **monthly Construction Cost Indices (CCI)**. The objective is to identify accurate and reliable forecasting approaches that can support cost planning, budgeting, and decision-making in the construction industry.

## 🎯 Objectives

* Forecast future Construction Cost Index values.
* Compare traditional statistical and machine learning approaches.
* Evaluate the performance of individual and hybrid forecasting models.
* Identify the most effective model based on forecasting accuracy.

## 📊 Dataset

The study uses real-world monthly Construction Cost Index data covering **January 1990 to July 2014**, with **295 observations**.

## 🔬 Models Used

* ARIMA
* SARIMA
* Exponential Smoothing (ETS)
* SARIMA + XGBoost Hybrid Model
* ETS + XGBoost Hybrid Model

## ⚙️ Methodology

1. Data collection and preprocessing
2. Date format standardization
3. Missing value and outlier handling
4. Time series visualization and decomposition
5. Stationarity testing using the ADF test
6. Model development and forecasting
7. Time series cross-validation
8. Model performance comparison

The models were evaluated using **MAE, RMSE, and R²**.

## 📈 Results

The **SARIMA + XGBoost hybrid model** achieved the best overall performance, with:

* **MAE:** 0.0043
* **RMSE:** 0.0051
* **R²:** 0.8489

SARIMA also performed strongly among the standalone statistical models.

## 🛠️ Technologies & Tools

* Python
* R
* Time Series Analysis
* Statistical Modeling
* Machine Learning
* XGBoost
* Data Visualization

## 📁 Project Structure

```text
├── data/
├── notebooks/
├── scripts/
├── results/
├── thesis/
└── README.md
```

## 👨‍🎓 Authors

**Mahipal**
**Prabhat**

Central University of Punjab

## 📄 Project Type

Master's Thesis — M.Sc. Statistics

## 🔑 Keywords

Construction Cost Index, Time Series Forecasting, ARIMA, SARIMA, ETS, XGBoost, Hybrid Models, Machine Learning, Statistical Forecasting, Construction Cost Prediction.
