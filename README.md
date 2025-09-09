# 🏙️ NYC Airbnb Price Prediction

Predict Airbnb listing prices in New York City using advanced machine learning models including XGBoost, LightGBM, Random Forest, and more. This project covers the full machine learning workflow from data exploration to model tuning and evaluation.

---

## 📊 Dataset

The NYC Airbnb 2019 dataset contains detailed listing information such as price, neighborhood, room type, reviews, and availability across all NYC boroughs.

- File location: `data/AB_NYC_2019.csv`

---

## ⚙️ Tech Stack

- Data analysis and visualization with pandas, numpy, matplotlib, seaborn  
- Modeling with scikit-learn, XGBoost, LightGBM, and hyperparameter tuning via RandomizedSearchCV  
- Model saving and loading using joblib  

---

## 🔍 Project Overview

### 1. Data Exploration & Visualization

Explore distributions of prices, room types, and neighborhoods. Analyze correlations and visualize listings geographically. Perform outlier detection and handle missing data.

### 2. Feature Engineering

Impute missing values using modes, extract date components from review dates, create outlier flags via z-score and IQR, one-hot encode categorical variables, scale numeric features, and apply binning techniques.

### 3. Model Training & Hyperparameter Tuning

Compare multiple regression models including Ridge, Lasso, Random Forest, Gradient Boosting, AdaBoost, Decision Tree, SVR, KNN, LightGBM, and XGBoost. Use RandomizedSearchCV to optimize hyperparameters within pipelines that combine preprocessing and modeling. Target variable (price) is log-transformed for stability.

### 4. Model Evaluation & Selection

Evaluate models using Root Mean Squared Error (RMSE) on predicted prices. Visualize predicted vs actual prices and select the best-performing model.

---

## 🚀 Getting Started

- Clone the repository.  
- Download and place the dataset in the `data/` folder.  
- Run provided notebooks or scripts for data preprocessing, model training, and evaluation.  
- Access saved models in the `models/` directory.

---

## 📦 Project Structure

- `data/` — Original dataset files  
- `models/` — Saved trained models (e.g., `.joblib` files)  
- `notebooks/` — Jupyter notebooks covering EDA, preprocessing, and modeling  
- `README.md` — Project documentation

---

## 📈 Insights

- Ensemble models such as XGBoost and LightGBM outperform simpler linear models.  
- Thoughtful feature engineering including date extraction and outlier flags improves prediction accuracy.  
- Log-transforming prices helps stabilize model training and results.

---

## 🙌 Contributions & Feedback

Contributions and suggestions are welcome! Please open issues or pull requests to improve the project.

---

**Happy modeling! 🚀**
