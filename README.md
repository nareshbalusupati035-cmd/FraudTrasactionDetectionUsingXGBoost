📌 Fraud Transaction Detection using Machine Learning

This project focuses on detecting fraudulent financial transactions using advanced machine learning techniques. It leverages data preprocessing, class imbalance handling, hyperparameter optimization, and ensemble models to build a robust fraud detection system.

🚀 Project Overview

Financial fraud is a critical issue in digital transactions. This project aims to build an intelligent classification model that can accurately distinguish between fraudulent and legitimate transactions.

Key highlights:

Handles imbalanced datasets using SMOTE
Applies feature scaling and encoding
Uses Optuna for hyperparameter tuning
Compares performance of XGBoost and Random Forest models
Provides detailed evaluation metrics and visualizations
📂 Dataset

The dataset contains transaction-level data with features such as:

Transaction Amount
Location
Transaction Type
Fraud Flag (Target Variable)
⚙️ Technologies Used
Python 🐍
Pandas & NumPy
Scikit-learn
XGBoost
Optuna (Hyperparameter Optimization)
Imbalanced-learn (SMOTE)
Matplotlib & Seaborn (Visualization)
🧠 Machine Learning Workflow
1. Data Preprocessing
Removed unnecessary columns (TransactionID, Date)
Encoded categorical variables using Label Encoding
Standardized numerical features
2. Handling Class Imbalance
Applied SMOTE (Synthetic Minority Oversampling Technique) to balance fraud vs non-fraud cases
3. Model Training
XGBoost Classifier (with Optuna tuning)
Random Forest Classifier (baseline comparison)
4. Hyperparameter Optimization
Used Optuna to find the best parameters for XGBoost:
n_estimators
max_depth
learning_rate
subsample, etc.
📊 Model Evaluation

The models were evaluated using:

✅ Accuracy Score
📊 ROC-AUC Score
🔍 Classification Report
📉 Confusion Matrix
📈 Visualizations
Fraud vs Non-Fraud distribution
Transaction amount distribution
Feature importance (XGBoost)
Confusion matrix heatmap
Simulated training loss & accuracy curves
Fraud distribution by location
🔥 Results
Optimized XGBoost model achieved strong performance in detecting fraud
Improved recall for minority (fraud) class due to SMOTE
Feature importance analysis highlights key drivers of fraud detection
📌 Key Insights
Class imbalance significantly impacts fraud detection performance
SMOTE improves detection of rare fraud cases
Hyperparameter tuning boosts model accuracy and robustness
Transaction amount and location play important roles in fraud prediction
🛠️ Future Improvements
Deploy model using Flask / FastAPI
Add real-time fraud detection pipeline
Experiment with deep learning models
Use more advanced feature engineering
📎 How to Run
pip install -r requirements.txt
python main.py
