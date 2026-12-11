🌳 DECISION TREE CLASSIFIER – HEART DISEASE PREDICTION



🚀 MACHINE LEARNING ALGORITHMS SERIES – PROJECT 11



<p align="center">

&#x20; <b>Predicting Heart Disease Using Machine Learning</b>

</p>---



📌 PROJECT OVERVIEW



This project focuses on predicting the presence of heart disease using a Decision Tree Classifier.



The model analyzes patient health-related features and predicts whether a person has heart disease or not.



The project includes data preprocessing, exploratory data analysis, model training, hyperparameter tuning, evaluation, and prediction.



🎯 PROJECT OBJECTIVES



\- Understand the Decision Tree Classification Algorithm.

\- Perform data cleaning and preprocessing.

\- Explore patient health-related data.

\- Train a Decision Tree Classification model.

\- Improve model performance using GridSearchCV.

\- Evaluate model performance using different metrics.

\- Identify important features for prediction.



📂 PROJECT STRUCTURE



Decision\_Tree\_Heart\_Disease\_Prediction\_11/

│

├── dataset/

│   └── processed.cleveland.data

│

├── notebooks/

│   └── Decision\_Tree\_Heart\_Disease\_Prediction.ipynb

│

├── graphs/

│

├── model/

│   └── decision\_tree\_heart\_disease\_model.pkl

│

├── reports/

│   ├── decision\_tree\_model\_comparison.csv

│   ├── decision\_tree\_feature\_importance.csv

│   ├── decision\_tree\_predictions.csv

│   └── decision\_tree\_performance.csv

│

├── .gitignore

├── requirements.txt

└── README.md



📊 DATASET INFORMATION



Dataset: UCI Heart Disease – Cleveland Dataset



The dataset contains patient health information and medical test-related attributes.



Target Variable:



\- "0" – No Heart Disease

\- "1" – Heart Disease



Important Features:



\- Age

\- Sex

\- Chest Pain Type

\- Resting Blood Pressure

\- Cholesterol

\- Fasting Blood Sugar

\- Resting ECG

\- Maximum Heart Rate

\- Exercise-Induced Angina

\- Oldpeak

\- Slope

\- Number of Major Vessels

\- Thal



⚙️ TECHNOLOGIES USED



\- Python

\- NumPy

\- Pandas

\- Matplotlib

\- Seaborn

\- Scikit-learn

\- Joblib

\- Jupyter Notebook



🔍 PROJECT WORKFLOW



1\. Importing Required Libraries

2\. Loading Dataset

3\. Data Understanding

4\. Missing Value Detection

5\. Data Cleaning

6\. Handling Missing Values

7\. Duplicate Removal

8\. Exploratory Data Analysis (EDA)

9\. Data Visualization

10\. Feature and Target Separation

11\. Train-Test Split

12\. Decision Tree Model Training

13\. Model Prediction

14\. Model Evaluation

15\. Hyperparameter Tuning using GridSearchCV

16\. Best Model Selection

17\. Feature Importance Analysis

18\. Model Comparison

19\. Model Saving

20\. Report Generation



🤖 MACHINE LEARNING ALGORITHM



Decision Tree Classifier



Decision Tree is a supervised machine learning algorithm used for classification and regression tasks.



It makes decisions using a tree-like structure containing:



\- Root Node

\- Decision Nodes

\- Branches

\- Leaf Nodes



In this project, Decision Tree Classifier is used to predict heart disease.



Hyperparameter Tuning



GridSearchCV was used to find the best hyperparameters.



Parameters tested:



\- Criterion: Gini, Entropy

\- Max Depth: 2, 3, 4, 5, None

\- Min Samples Split: 2, 5, 10

\- Min Samples Leaf: 1, 2, 4



📈 MODEL PERFORMANCE



Baseline Decision Tree Model



Evaluation Metric| Score

Accuracy| 73.77%

Precision| 0.7513

Recall| 0.7377

F1-Score| 0.7372

ROC-AUC| 0.7440



Tuned Decision Tree Model



Evaluation Metric| Score

Accuracy| 77.05%

Precision| 0.7776

Recall| 0.7705

F1-Score| 0.7707

ROC-AUC| 0.8777



🏆 MODEL COMPARISON



Metric| Baseline| Tuned

Accuracy| 73.77%| 77.05%

Precision| 0.7513| 0.7776

Recall| 0.7377| 0.7705

F1-Score| 0.7372| 0.7707

ROC-AUC| 0.7440| 0.8777



Result: The tuned Decision Tree model achieved better performance than the baseline model.



📉 VISUALIZATIONS



The following graphs were generated and saved:



\- Heart Disease Distribution

\- Age Distribution

\- Gender Distribution

\- Age vs Heart Disease

\- Correlation Matrix

\- Decision Tree Confusion Matrix

\- Decision Tree ROC Curve

\- Best Decision Tree ROC Curve

\- Model Accuracy Comparison

\- Feature Importance

\- Decision Tree Visualization



💾 SAVED MODEL AND REPORTS



Trained Model:

"decision\_tree\_heart\_disease\_model.pkl"



Generated Reports:



\- Model Comparison Report

\- Feature Importance Report

\- Prediction Results

\- Model Performance Report



💡 KEY LEARNINGS



\- Understanding Decision Tree Classification.

\- Data preprocessing and missing value handling.

\- Exploratory Data Analysis.

\- Model training and testing.

\- Hyperparameter optimization using GridSearchCV.

\- Classification performance evaluation.

\- Feature importance analysis.

\- Saving trained ML models using Joblib.



⚠️ DISCLAIMER



This project is created for educational and machine learning practice purposes only.



The model is not intended for medical diagnosis or clinical decision-making. Its predictions should not replace professional medical advice.



👩‍💻 AUTHOR



Machine Learning Algorithms Series – Project 11



Built with ❤️ using Python and Machine Learning.



\---



⭐ If you find this project useful, consider giving it a star!

