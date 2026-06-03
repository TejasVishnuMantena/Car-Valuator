# 🚗 Car Valuator – AI-Powered Used Car Price Prediction

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Random%20Forest-green.svg)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange.svg)
![Status](https://img.shields.io/badge/Status-Completed-success.svg)

## 📌 Overview

Car Valuator is a Machine Learning project that predicts the resale value of used cars using historical vehicle data and advanced regression techniques.

The project performs:

- Data Cleaning & Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Model Training using Random Forest Regressor
- Performance Evaluation
- Feature Importance Analysis
- Data Visualization

The objective is to help users estimate the market selling price of a vehicle based on factors such as age, kilometers driven, fuel type, transmission type, and ownership history.

---

## 🎯 Problem Statement

Determining a fair resale value for a used vehicle can be difficult due to multiple influencing factors.

This project leverages Machine Learning to:

✅ Reduce pricing uncertainty

✅ Improve valuation accuracy

✅ Assist buyers and sellers in decision-making

✅ Demonstrate practical ML workflow implementation

---

## 📂 Dataset

The dataset contains information about used cars including:

| Feature | Description |
|----------|-------------|
| Car_Name | Name of the car |
| Year | Manufacturing year |
| Selling_Price | Selling price of vehicle |
| Present_Price | Current showroom price |
| KM_Driven | Total kilometers driven |
| Fuel_Type | Petrol/Diesel/CNG |
| Seller_Type | Dealer or Individual |
| Transmission | Manual or Automatic |
| Owner | Number of previous owners |

---

## ⚙️ Feature Engineering

Additional features were created to improve model performance.

### Car Age

```python
Car_Age = Current_Year - Year
```

### Kilometers Driven Per Year

```python
KM_Per_Year = KM_Driven / (Car_Age + 1)
```

These engineered features help the model better understand depreciation patterns.

---

## 📊 Exploratory Data Analysis

The project includes visualizations such as:

### Vehicle Price Distribution
- Histogram
- KDE Curve

### Price vs Vehicle Age
- Depreciation Trend Analysis
- Regression Plot

### Correlation Matrix
- Heatmap of Numerical Features

### Feature Importance
- Top Features influencing vehicle prices

### Actual vs Predicted Prices
- Model Performance Visualization

---

## 🧠 Machine Learning Model

### Random Forest Regressor

```python
RandomForestRegressor(
    n_estimators=1000,
    max_depth=30,
    min_samples_split=4,
    min_samples_leaf=2,
    random_state=42,
    n_jobs=-1
)
```

### Why Random Forest?

- Handles nonlinear relationships
- Reduces overfitting
- Robust against noisy data
- High predictive accuracy
- Provides feature importance scores

---

## 🔬 Model Pipeline

```text
Dataset
   │
   ▼
Data Cleaning
   │
   ▼
Feature Engineering
   │
   ▼
Encoding Categorical Features
   │
   ▼
Train-Test Split
   │
   ▼
Random Forest Training
   │
   ▼
Prediction
   │
   ▼
Model Evaluation
```

---

## 📈 Evaluation Metrics

The model is evaluated using:

### Mean Absolute Error (MAE)

Measures average prediction error.

### Mean Squared Error (MSE)

Penalizes larger prediction errors.

### R² Score

Measures how well the model explains price variance.

```python
MAE
MSE
R2 Score
```

Higher R² indicates better predictive performance.

---

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook

---

## 📁 Project Structure

```text
Car-Valuator/
│
├── Car data.csv
├── model.ipynb
├── README.md
│
└── outputs/
    ├── price_distribution.png
    ├── depreciation_curve.png
    ├── feature_importance.png
    └── correlation_heatmap.png
```


---

## 💡 Future Improvements

- Deploy as a web application using Flask or Streamlit
- Hyperparameter optimization using GridSearchCV
- Model comparison with XGBoost and LightGBM
- Real-time vehicle valuation API
- Integration with online automobile marketplaces

---

## 📚 Learning Outcomes

Through this project, I gained hands-on experience in:

- Data Preprocessing
- Exploratory Data Analysis
- Feature Engineering
- Machine Learning Model Development
- Model Evaluation
- Data Visualization
- Predictive Analytics

---

## 👨‍💻 Author

**Developed by Vishnu Mantena**
> *"Transforming Vehicle Data into Intelligent Price Predictions 🚗📈"*


---
