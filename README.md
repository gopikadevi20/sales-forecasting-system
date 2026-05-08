sales-forecasting-system
Developed an end-to-end time series forecasting system as part of the Quickhyre AI assessment process. The project predicts future sales using ARIMA, Prophet, XGBoost, and LSTM models with feature engineering, model comparison, and FastAPI-based REST API deployment.



End-to-End Time Series Forecasting System with API

 Project Overview

This project is a production-style end-to-end time series forecasting system developed to predict the next 8 weeks of sales for different states using historical sales data.
The system performs:
- Data preprocessing
- Feature engineering
- Multiple forecasting model training
- Model comparison and selection
- REST API deployment using FastAPI

The project demonstrates practical implementation of machine learning, statistical forecasting, deep learning, and backend API integration.

 Dataset Information

The dataset contains historical sales records with the following columns:

| Column | Description |
|---|---|
| State | State name |
| Date | Historical sales date |
| Total | Total sales value |
| Category | Product category |

Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Statsmodels (ARIMA/SARIMA)
- Facebook Prophet
- TensorFlow / Keras (LSTM)
- FastAPI
- Uvicorn

 Features Implemented

Data Preprocessing
- Converted dates into datetime format
- Sorted data chronologically
- Handled missing values
- Handled missing dates
- Cleaned invalid records

Feature Engineering
- Lag Features
  - lag_1
  - lag_7
  - lag_30
- Rolling Mean
- Rolling Standard Deviation
- Month Feature
- Day of Week Feature

Forecasting Models

The following forecasting models were implemented and compared:

1. ARIMA / SARIMA
2. Facebook Prophet
3. XGBoost
4. LSTM

The best model was selected automatically using evaluation metrics.

Model Evaluation
Models were evaluated using:
- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)
The model with the lowest forecasting error was selected as the final model.
API Development
A REST API was built using FastAPI.
 Endpoint
bash
/forecast/{state}
