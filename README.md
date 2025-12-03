# 📌 Project Description: Employee Attrition Prediction & Retention Strategy Using Machine Learning

This project focuses on analyzing employee data to understand factors leading to attrition (employees leaving the company) and building machine-learning models to predict which employees are at risk of leaving. The final output also includes data-driven retention strategies based on predicted probabilities.

🔍 1. Data Quality Check

- The project begins with:

- Identifying missing values

Ensuring data is clean and ready for analysis
This step ensures reliability before any modeling or visualization.

📊 2. Exploratory Data Analysis (EDA)

Several analyses and visualizations were performed to understand employee behavior:

- Correlation heatmap to find relationships between features

- Distribution plots for salary, satisfaction level, number of projects, etc.

- Bar charts to analyze trends such as project count

This helps reveal which factors contribute most to employees leaving.

🧩 3. Clustering of Employees Who Left

Employees who left were grouped using unsupervised learning:

- Clustering based on satisfaction levels, project count, work hours, evaluation score, etc.

- Helps identify common patterns among employees who resigned.

⚖️ 4. Handling Class Imbalance with SMOTE

Because fewer employees leave compared to those who stay:

- SMOTE upsampling is used to balance the dataset

- Ensures fair training for machine-learning models

🤖 5. Machine Learning Model Training (5-Fold Cross-Validation)

Three different models are trained and compared:

1. Logistic Regression

2. Random Forest Classifier

3. Gradient Boosting Model

Cross-validation ensures stable and generalizable results.

📈 6. Model Evaluation

Models are evaluated using:

- ROC Curve & AUC Score

- Confusion Matrix

- Accuracy, precision, recall, and F1-score

These metrics help determine which model performs best at predicting attrition.

🎯 7. Retention Strategy Recommendations

Based on predicted attrition probabilities:

- High-risk employees are identified.

- Strategies are generated, such as workload balancing, salary adjustments, and engagement programs.

This makes the project useful for HR teams to prevent attrition before it happens.
