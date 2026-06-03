# 📊 Task 1 – Sales Prediction using Linear Regression

## 🧠 Project Overview
This project implements a Simple Linear Regression model to predict product sales based on advertising expenditure. The model analyzes how TV advertising budget impacts sales and builds a predictive model using machine learning.

---

## 🎯 Objective
- To analyze relationship between advertising spend and sales
- To build a predictive regression model
- To evaluate model performance using standard metrics

---

## 📁 Dataset Information
The dataset contains advertising budgets and corresponding sales data.

**Columns:**
- TV – Advertising budget spent on TV
- Radio – Advertising budget spent on Radio
- Newspaper – Advertising budget spent on Newspaper
- Sales – Product sales

Dataset Source:  
https://www.kaggle.com/datasets/bumba5341/advertisingcsv

---

## ⚙️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

## 🧪 Machine Learning Workflow

### 1. Data Preprocessing
- Loaded dataset using Pandas
- Cleaned column names
- Checked missing values

### 2. Feature Selection
- Input (X): TV Advertising Budget
- Output (y): Sales

### 3. Model Training
- Used Linear Regression model
- Split dataset into training and testing sets (80/20)

### 4. Model Evaluation
- Mean Squared Error (MSE)
- R² Score

### 5. Visualization
- Plotted regression line for TV vs Sales

---

## 📌 Model Used
Simple Linear Regression

y = mx + c

Where:
- y = Sales
- x = TV Advertising Spend
- m = slope (coefficient)
- c = intercept

---

## 🚀 How to Run the Project

### 1. Clone Repository
git clone https://github.com/MedhaviShenvi11/Task1-Sales-Prediction-Linear-Regression.git

### 2. Navigate to Folder
cd Task1-Sales-Prediction-Linear-Regression

### 3. Install Dependencies
pip install pandas numpy matplotlib scikit-learn

### 4. Run the Program
python sales_model.py

---

## 📊 Expected Output
- Model Coefficient
- Intercept
- Mean Squared Error
- R² Score
- Graph of regression line

---

## 👨‍💻 Author
Medhavi Shenvi

---

## 📌 Future Improvements
- Multiple Linear Regression (TV + Radio + Newspaper)
- Model deployment using Flask/Streamlit
- Save model using Pickle