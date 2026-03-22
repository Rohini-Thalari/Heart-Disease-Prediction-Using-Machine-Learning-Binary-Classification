❤️ Heart Disease Prediction Using Machine Learning
Binary Classification Project

Predict the presence of heart disease using supervised machine learning techniques.

Tech Stack: Python • Scikit-learn • Pandas • Matplotlib • Jupyter Notebook

📖 Project Overview

Heart disease remains one of the leading causes of mortality worldwide. Early detection plays a crucial role in improving patient outcomes and reducing risk.

This project implements an end-to-end machine learning pipeline to predict whether a patient is likely to have heart disease. The problem is framed as a binary classification task, where:

1 → Presence of heart disease
0 → Absence of heart disease

The workflow follows a standard data science lifecycle—from data exploration to model evaluation—ensuring both accuracy and interpretability.

✨ Key Features
Binary classification model for heart disease prediction
Comprehensive Exploratory Data Analysis (EDA) with visual insights
Training and comparison of multiple ML algorithms
Performance evaluation using robust metrics:
Accuracy
Precision
Recall
F1-Score
ROC-AUC
Visualization of:
Confusion Matrix
ROC Curves
Feature importance analysis to identify critical health indicators
Well-structured and documented Jupyter Notebook
📁 Project Structure
File	Description
Heart disease Prediction.ipynb	Complete ML pipeline (EDA → Training → Evaluation)
heart.csv	Dataset containing patient clinical data
Requirements	Python dependencies
README.md	Project documentation
📊 Dataset Description

The dataset used is the Cleveland Heart Disease dataset from the UCI Machine Learning Repository.

Total records: 303
Features: 13 clinical attributes + 1 target variable
Feature Details
Feature	Description	Type
age	Age of patient (years)	Numeric
sex	Gender (1 = male, 0 = female)	Binary
cp	Chest pain type (0–3)	Categorical
trestbps	Resting blood pressure (mm Hg)	Numeric
chol	Serum cholesterol (mg/dl)	Numeric
fbs	Fasting blood sugar > 120 mg/dl	Binary
restecg	Resting ECG results (0–2)	Categorical
thalach	Maximum heart rate achieved	Numeric
exang	Exercise-induced angina	Binary
oldpeak	ST depression induced by exercise	Numeric
slope	Slope of peak exercise ST segment	Categorical
ca	Number of major vessels (0–3)	Numeric
thal	Thalassemia type	Categorical
target	Heart disease diagnosis	Binary (Target)
🔍 Machine Learning Pipeline
Data Loading
Load dataset using pandas and inspect structure, types, and missing values
Exploratory Data Analysis (EDA)
Analyze distributions, correlations, and class balance
Data Preprocessing
Handle missing values
Encode categorical variables
Scale numerical features
Train-Test Split
Split dataset (e.g., 80/20) using train_test_split
Model Training
Train multiple classifiers:
Logistic Regression
K-Nearest Neighbors (KNN)
Support Vector Machine (SVM)
Decision Tree
Random Forest
Model Evaluation
Compare models using multiple performance metrics
Visualization
Plot confusion matrices and ROC curves
Model Selection
Identify and summarize the best-performing model
🤖 Models Compared
Model	Description
Logistic Regression	Interpretable baseline model
KNN	Captures local data patterns
SVM	Effective in high-dimensional spaces
Decision Tree	Handles non-linear relationships
Random Forest	Ensemble method reducing overfitting
📈 Evaluation Metrics
Metric	Description
Accuracy	Overall correctness of predictions
Precision	Correctness of positive predictions
Recall (Sensitivity)	Ability to detect actual positives
F1-Score	Balance between precision and recall
ROC-AUC	Class separation capability
Confusion Matrix	Detailed prediction breakdown
🛠️ Tech Stack
Library	Purpose
pandas	Data manipulation and preprocessing
numpy	Numerical computations
matplotlib	Data visualization
seaborn	Statistical plots
scikit-learn	ML models and evaluation
Jupyter Notebook	Development environment
🚀 Getting Started
1. Clone the Repository
git clone https://github.com/Rohini-Thalari/Heart-Disease-Prediction-Using-Machine-Learning-Binary-Classification.git
cd Heart-Disease-Prediction-Using-Machine-Learning-Binary-Classification
2. Install Dependencies
pip install -r Requirements
3. Run the Notebook
jupyter notebook "Heart disease Prediction.ipynb"

Execute all cells sequentially to reproduce the full workflow.

👩‍💻 Author

Rohini Thalari
GitHub: https://github.com/Rohini-Thalari
