# 🏠 Boston Housing Price Prediction

This project performs **Exploratory Data Analysis (EDA)**, **data cleaning**, **feature transformation**, and **machine learning regression** on the classic **Boston Housing dataset** to predict median house prices (`MEDV`).  
It includes preprocessing, dimensionality reduction using **PCA**, and model training with **Linear Regression** and **Random Forest**.

---

## 📘 Project Overview

The goal of this project is to:
- Analyze and clean the dataset for missing values, duplicates, and outliers.  
- Explore correlations between variables using heatmaps and distribution plots.  
- Apply feature scaling and PCA for dimensionality reduction.  
- Train regression models to predict housing prices.  
- Evaluate model performance using standard regression metrics.

---

## 🧹 Data Cleaning & Preprocessing

Performed comprehensive cleaning and preprocessing:
- Handled **missing values**, **duplicates**, and **inconsistent data**  
- Dropped unnecessary columns and converted data types  
- Applied **IQR-based outlier detection**  
- Replaced outliers with **median/mean values**  
- Applied **log transformations** to skewed columns (`CRIM`, `ZN`, `B`, `MEDV`)  
- Standardized features using **StandardScaler**

---

## 📊 Exploratory Data Analysis (EDA)

Visualized data insights through:
- **Correlation heatmap** to detect strong relationships  
- **Distribution plots** of target variable (`MEDV`)  
- **Boxplots** to identify outliers  
- Quick statistical overview using `df.describe()`  

---

## 🧠 Feature Engineering & Dimensionality Reduction

- Applied **Principal Component Analysis (PCA)** to reduce feature dimensionality  
- Plotted explained variance and cumulative variance  
- Visualized first two principal components  

---

## 🤖 Model Training

Trained two regression models for performance comparison:

| Model | MSE | RMSE | R² |
|--------|-----|------|----|
| Linear Regression | — | — | — |
| Random Forest | — | — | — |

*(Fill in actual results after running the notebook)*

---

## 🧪 Evaluation Metrics

- **Mean Squared Error (MSE)**  
- **Root Mean Squared Error (RMSE)**  
- **R² Score**

Visualized residuals and predictions for interpretation.

---

## 📦 Technologies Used

- Python 🐍  
- NumPy, Pandas, Matplotlib, Seaborn  
- scikit-learn (PCA, Linear Regression, Random Forest)  

---

## 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/<your-username>/Boston-Housing-Price-Prediction.git
cd Boston-Housing-Price-Prediction

# Install dependencies
pip install -r requirements.txt

# Run Jupyter Notebook
jupyter notebook Boston_Housing_Price_Prediction.ipynb
