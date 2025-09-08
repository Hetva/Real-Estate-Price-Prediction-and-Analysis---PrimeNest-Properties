# Real-Estate-Price-Prediction-and-Analysis---PrimeNest-Properties

# 🏡 Real Estate Price Prediction using Machine Learning

## 📌 Project Overview
This project implements an **end-to-end Machine Learning pipeline** for predicting real estate property prices.  
It covers **data preprocessing, feature engineering, exploratory data analysis (EDA), model training, evaluation, and deployment** using Python and Scikit-learn.

---

## 🔧 Tech Stack
- **Language:** Python  
- **Libraries:** Pandas, NumPy, Matplotlib, Scikit-learn, Joblib  
- **Tools:** Jupyter Notebook, GitHub  

---

## 🚀 Project Workflow

### 1. Data Preprocessing
- Handled missing values and outliers.  
- Applied **One-Hot Encoding** for categorical variables.  
- Scaled numerical features using **Pipelines**.  
- Split the dataset into training and test sets.

### 2. Exploratory Data Analysis (EDA)
- Analyzed feature correlations with target variable (house prices).  
- Visualized distributions, patterns, and trends in the dataset.  
- Identified **median income** and **location** as strong predictors.

### 3. Model Development
Tested multiple regression models:
- **Linear Regression**  
- **Decision Tree Regressor**  
- **Random Forest Regressor**

### 4. Model Evaluation
- Evaluated models using **Mean Squared Error (MSE)** and **Root Mean Squared Error (RMSE)**.  
- Applied **10-fold Cross Validation** for robust evaluation.  
- Automated logging of results into `model_evaluation_results.txt`.  
- Selected the **best model** based on lowest mean RMSE.

### 5. Model Deployment
- Saved the best-trained model using **Joblib** (`PrimeNest.joblib`).  
- Reloaded the model for predictions on new unseen data.  
- Automated prediction pipeline ensures reproducibility.

---

## 📊 Results
- **Random Forest Regressor** delivered the best performance with the lowest RMSE.  
- Predictions align closely with actual prices.  
- The model can be integrated into real-world applications for property value estimation.

---

