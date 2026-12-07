# Logistic-Regression-Heart-Disease-Prediction
Heart Disease Prediction using Logistic Regression in Python

## Project Overview
This project uses Logistic Regression, a supervised machine learning algorithm, to predict the presence or absence of heart disease based on patient health-related features.

## Dataset
The Heart Disease dataset contains 303 records and 13 input features.

Some features include:
- Age
- Sex
- Chest Pain Type
- Resting Blood Pressure
- Cholesterol
- Maximum Heart Rate
- Exercise-Induced Angina

Target:
- 0 – No Heart Disease
- 1 – Heart Disease Present

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Load and explore the dataset.
2. Check and handle missing values.
3. Remove duplicate records.
4. Convert the target into binary classification.
5. Separate input features and target.
6. Split data into training and testing sets.
7. Apply feature scaling using StandardScaler.
8. Train the Logistic Regression model.
9. Make predictions.
10. Evaluate the model using classification metrics.
11. Visualize the confusion matrix.
12. Experiment with different classification thresholds.
13. Predict using unseen data.

## Model Performance

- Accuracy: 86.89%
- Precision: 81.25%
- Recall: 92.86%
- F1-Score: 86.67%

## Threshold Experiment

| Threshold | Accuracy |
|---|---:|
| 0.3 | 80.33% |
| 0.5 | 86.89% |
| 0.7 | 90.16% |

## Conclusion
This project helped me understand Logistic Regression, binary classification, feature scaling, model evaluation, probability prediction, and threshold tuning.

**Note:** This project is developed for educational purposes and is not intended for medical diagnosis.

## Author
Gnana Prasunambika
