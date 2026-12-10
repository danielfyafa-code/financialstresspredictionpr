# Customer Liquidity Stress Prediction Using Machine Learning

## 1. Project Overview

This project uses machine learning to predict whether a customer is likely to experience liquidity stress within the next 30 days.

It analyses customer demographics, transaction behaviour and account balance patterns to identify financial behaviours associated with potential liquidity challenges.

## 2. Business Problem

Financial institutions need to identify customers who may experience liquidity difficulties early enough to provide appropriate support.

This project explores how machine learning can use customer financial activity to predict potential liquidity stress.

## 3. Project Objectives

- Perform data cleaning and validation.
- Conduct exploratory data analysis (EDA).
- Engineer meaningful financial behaviour features.
- Preprocess numerical and categorical variables.
- Build and compare classification models.
- Evaluate model performance.
- Generate predictions for unseen customer records.

## 4. Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Git and GitHub

## 5. Project Workflow

1. Data loading and understanding.
2. Data cleaning and validation.
3. Exploratory data analysis.
4. Feature engineering.
5. Data preprocessing and encoding.
6. Model development.
7. Model evaluation and comparison.
8. Feature importance analysis.
9. Cross-validation.
10. Classification threshold selection.
11. Final model training.
12. Test predictions and submission.

## 6. Machine Learning Models

Three classification algorithms were developed and compared:

- Logistic Regression
- Decision Tree
- Random Forest

Random Forest achieved the strongest overall validation performance and was selected for final prediction.

## 7. Model Evaluation

The selected Random Forest model achieved the following validation results at a classification threshold of 0.50:

| Metric | Score |
|---|---:|
| Accuracy | 80.76% |
| Precision | 41.61% |
| Recall | 70.08% |
| F1 Score | 52.22% |
| ROC-AUC | 84.52% |
| PR-AUC | 54.29% |

### Cross-validation

Leakage-safe 5-fold stratified cross-validation produced:

- Accuracy: 81.19% ± 0.45%
- Precision: 42.49% ± 0.84%
- Recall: 71.67% ± 1.07%
- F1 Score: 53.35% ± 0.91%
- ROC-AUC: 85.29% ± 0.56%
- PR-AUC: 55.68% ± 1.48%

## 8. Feature Importance

Feature importance analysis identified the following important predictors:

- Recent account balance movement.
- Older and recent average balances.
- Changes in account balances.
- Deposit transaction values.
- Received transaction values.
- Withdrawal transaction patterns.

These features indicate predictive associations, not necessarily causal relationships.

## 9. Classification Threshold Selection

The classification threshold was adjusted from 0.50 to 0.55 after validation analysis.

At 0.55, the model achieved:

| Metric | Score |
|---|---:|
| Accuracy | 83.83% |
| Precision | 46.94% |
| Recall | 60.00% |
| F1 Score | 52.67% |

The adjusted threshold improved precision and accuracy but reduced recall.

## 10. Final Predictions

The final Random Forest pipeline was trained on the complete training dataset and used to generate predictions for 30,000 test records.

Prediction distribution:

- Class 0 (No predicted liquidity stress): 24,116 (80.39%).
- Class 1 (Predicted liquidity stress): 5,884 (19.61%).

The predictions were saved in `liquidity_stress_predictions.csv`.

## 11. Project Files

| File | Description |
|---|---|
| `customerliquiditystress.ipynb` | Complete machine learning workflow |
| `liquidity_stress_predictions.csv` | Final test predictions |
| `requirements.txt` | Required Python packages |
| `README.md` | Project documentation |

12. Limitations

- The target variable is imbalanced.
- Some difference exists between training and validation performance.
- Classification threshold selection involves a precision-recall trade-off.
- The test dataset has no target labels, so actual test performance cannot be measured.
- Feature importance does not establish causality.

13. Conclusion

This project demonstrates the application of machine learning to customer financial behaviour for predicting potential liquidity stress.

The Random Forest model achieved the strongest overall validation performance among the evaluated algorithms. Account balance movements and transaction patterns were important predictive features.

The findings demonstrate the potential of predictive analytics to support early identification of customers who may be experiencing financial difficulties.

---

**Author:** Daniel Fyafa

**Project:** Customer Liquidity Stress Prediction Using Machine Learning
