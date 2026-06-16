# 🩺 Diabetes Prediction Project

## 📌 Overview

This project uses Machine Learning techniques to predict whether a patient has diabetes based on medical measurements.

The project covers the complete ML pipeline:
- Data loading
- Exploratory Data Analysis (EDA)
- Data preprocessing
- Feature engineering
- Model training
- Model evaluation


## 📂 Dataset

The project uses the Diabetes Dataset.

Features include:

- Pregnancies
- Glucose
- Blood Pressure
- Skin Thickness
- Insulin
- BMI
- Diabetes Pedigree Function
- Age

🎯 Target:
- Outcome
  - 0 → Non-diabetic
  - 1 → Diabetic


## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Plotly
- YData Profiling
- Scikit-learn


## 🔍 Exploratory Data Analysis

Performed:

- Dataset information analysis
- Missing value detection
- Statistical analysis
- Feature distribution visualization
- Correlation heatmap
- Outlier detection using IQR method


## ⚙️ Data Preprocessing

Steps applied:

- Handled zero values as missing values in:
  - Glucose
  - BloodPressure
  - SkinThickness
  - Insulin
  - BMI

- Filled missing values using median imputation

- Removed outliers using IQR method

- Applied feature scaling using StandardScaler


## 🤖 Machine Learning Models

The following classification models were trained:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Random Forest Classifier


## 📊 Evaluation

Models were evaluated using:

- Accuracy Score


## 🚀 How to Run

```bash
git clone https://github.com/Shahdsafwat/diabetes_predict.git

cd diabetes_predict

pip install -r requirements.txt

jupyter notebook diabetes_dataset.ipynb
