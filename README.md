# Car Price Prediction Project 🚗

## 📌 Project Overview

This project focuses on building a **machine learning regression model** to predict car prices based on various features such as manufacturer, car specifications, mileage, and production year. The goal is to apply the full **data science workflow** starting from data exploration to model deployment readiness.

The project demonstrates practical skills in **data analysis, data preprocessing, feature engineering, machine learning modeling, and evaluation**.

---

## 📂 Dataset Description

The dataset contains information about used cars, where each row represents a single car listing. The data includes a mix of **categorical and numerical features** describing car specifications and characteristics.

### 🧾 Columns Description

Below is a detailed explanation of each column in the dataset:

* **ID**: Unique identifier for each car listing
* **Price**: Target variable – the selling price of the car
* **Levy**: Import tax or levy applied to the vehicle (numeric)
* **Manufacturer**: Car manufacturer (e.g., Toyota, BMW, Mercedes)
* **Model**: Specific car model name
* **Prod. year**: Year the car was manufactured
* **Category**: Car category/type (e.g., Sedan, SUV, Hatchback)
* **Leather interior**: Indicates whether the car has a leather interior (Yes/No)
* **Fuel type**: Type of fuel used (Petrol, Diesel, Hybrid, Electric, etc.)
* **Engine volume**: Engine capacity in liters (e.g., 2.0, 3.5)
* **Mileage**: Total distance the car has been driven (in kilometers)
* **Cylinders**: Number of engine cylinders
* **Gear box type**: Type of transmission (Automatic, Manual, Tiptronic, etc.)
* **Drive wheels**: Drive type (Front-wheel, Rear-wheel, All-wheel)
* **Doors**: Number of doors in the car
* **Wheel**: Steering wheel position (Left/Right)
* **Color**: Exterior color of the car
* **Airbags**: Number of airbags installed in the vehicle

---

## 🔍 Exploratory Data Analysis (EDA)

The following steps were performed during EDA:

* Inspecting dataset structure (`head`, `info`, `shape`, `describe`)
* Checking missing values and duplicates
* Visualizing numerical feature distributions
* Analyzing top car manufacturers
* Studying price distribution across manufacturers
* Exploring categorical features and their frequency

---

## 🧹 Data Cleaning

Data cleaning steps included:

* Removing duplicate records
* Handling missing and inconsistent values
* Cleaning numerical columns such as mileage and engine volume
* Converting data types where necessary

---

## 🛠 Feature Engineering

Several transformations were applied to improve model performance:

* Creating a new **Age** feature from the production year
* Removing irrelevant columns
* Encoding categorical variables using Label Encoding

---

## 🚨 Outlier Detection & Treatment

* Outliers were detected using the **Interquartile Range (IQR)** method
* Extreme values were removed to reduce their impact on model performance

---

## 🔄 Data Transformation

* Categorical features were converted into numerical form
* Final dataset prepared for machine learning models

---

## 🤖 Model Building

Multiple regression models were trained and compared:

* Linear Regression
* Decision Tree Regressor
* Random Forest Regressor
* Gradient Boosting Regressor
* XGBoost Regressor

---

## 📊 Model Evaluation

Models were evaluated using the following metrics:

* **R² Score**
* **Root Mean Squared Error (RMSE)**

Performance comparison was visualized using line plots to identify the best-performing model.

---

## 🏆 Best Model Selection

The **Gradient Boosting Regressor** achieved the best balance between accuracy and error and was selected as the final model.

---

## 💾 Model Saving

The final trained model was saved using **Pickle** for future use and deployment:

```python
Cars_Predictions.sav
```

---

## 🧠 Tools & Technologies Used

* Python
* Pandas & NumPy
* Matplotlib & Seaborn
* Scikit-learn
* XGBoost

---

## ⭐ Conclusion

This project showcases a complete end-to-end machine learning pipeline for regression problems and highlights practical data science skills applicable to real-world scenarios.

