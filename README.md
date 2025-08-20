# 🚗 Car Price Prediction (CarDekho Dataset)  

## 📌 Overview  
This project predicts the **selling price of cars** based on features such as model, year, mileage, fuel type, and other specifications.  
The dataset is taken from **CarDekho** and cleaned for missing values & categorical features before model training.  

---

## 🔑 Key Features  
- Preprocessing: handled missing values, dropped irrelevant columns (`car_name`, `brand`).  
- Exploratory Data Analysis (EDA): studied distributions of car attributes.  
- Feature Engineering: categorical encoding, separation of numerical/continuous/discrete features.  
- Machine Learning regression models applied.  
- Model Evaluation: measured performance with **R² score, RMSE, MAE**.  

---

## 🛠️ Tech Stack  
- **Python**  
- **Pandas, NumPy** – preprocessing  
- **Matplotlib, Seaborn, Plotly** – visualization  
- **Scikit-learn** – regression models, train-test split  
- **XGBoost / Gradient Boosting** – advanced models  

---

## 🤖 Algorithms Used  
- **Linear Regression**  
- **Decision Tree Regressor**  
- **Random Forest Regressor**  
- **Gradient Boosting Regressor**  
- **XGBoost Regressor**  

---

## 📊 Workflow  
1. Data Cleaning – imputation of missing values, column drops.  
2. Feature Engineering – identify numerical, categorical, continuous, and discrete features.  
3. Train-Test Split – prepare independent & dependent features.  
4. Model Training – fit regression models.  
5. Evaluation – compare models based on error metrics.  

---

## 🚀 Results  
- Regression models were able to predict car prices with high accuracy.  
- Feature importance analysis highlighted Year, Fuel Type, and Mileage as critical predictors.  
- **XGBoost Regressor** achieved the best performance over linear methods.  

---
