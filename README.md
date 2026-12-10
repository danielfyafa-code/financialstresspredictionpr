# &#x20;Customer Liquidity Stress Prediction Using Machine Learning

# 

# &#x20;1. Project Overview

# 

# This project uses machine learning to predict whether a customer is likely to experience liquidity stress within the next 30 days.

# 

# The project explores customer financial behaviour using mobile money transaction and account balance data to identify patterns associated with potential financial difficulties.

# 

# The goal is to develop a predictive model that can support early identification of customers who may require financial support or intervention.

# 

# &#x20;2. Business Problem

# 

# Financial institutions need ways to identify customers who may experience liquidity challenges before those challenges become severe.

# 

# By analyzing transaction patterns, account balances, deposits, withdrawals and other financial activities, machine learning can help identify customers who may be at risk of liquidity stress.

# 

# \## 3. Project Objectives

# 

# \- Understand and explore customer financial data.

# \- Clean and prepare the dataset for analysis.

# \- Perform exploratory data analysis (EDA).

# \- Engineer relevant financial behaviour features.

# \- Build and compare machine learning models.

# \- Evaluate model performance using appropriate classification metrics.

# \- Generate predictions for the test dataset.

# 

# &#x20;4. Tools and Technologies

# 

# \- Python

# \- Jupyter Notebook

# \- Pandas

# \- NumPy

# \- Matplotlib

# \- Seaborn

# \- Scikit-learn

# \- Git and GitHub

# 

# &#x20;5. Project Workflow

# 

# 1\. Data loading and understanding.

# 2\. Data cleaning and validation.

# 3\. Exploratory data analysis.

# 4\. Feature engineering.

# 5\. Data preprocessing.

# 6\. Model development.

# 7\. Model evaluation and comparison.

# 8\. Feature importance analysis.

# 9\. Cross-validation.

# 10\. Threshold selection.

# 11\. Final model training and prediction.

# 

# &#x20;6. Machine Learning Models

# 

# The following classification models were developed and evaluated:

# 

# \- Logistic Regression

# \- Decision Tree

# \- Random Forest

# 

# Random Forest achieved the strongest overall validation performance among the three models and was selected for final prediction.

# 

# &#x20;7. Model Evaluation

# 

# The selected Random Forest model achieved the following validation results at the default classification threshold of 0.50:

# 

# | Metric | Score |

# |---|---:|

# | Accuracy | 80.76% |

# | Precision | 41.61% |

# | Recall | 70.08% |

# | F1 Score | 52.22% |

# | ROC-AUC | 84.52% |

# | PR-AUC | 54.29% |

# 

# &#x20;Cross-Validation

# 

# Leakage-safe 5-fold stratified cross-validation produced:

# 

# \- Accuracy: 81.19% ± 0.45%

# \- Precision: 42.49% ± 0.84%

# \- Recall: 71.67% ± 1.07%

# \- F1 Score: 53.35% ± 0.91%

# \- ROC-AUC: 85.29% ± 0.56%

# \- PR-AUC: 55.68% ± 1.48%

# 

# &#x20;8. Feature Importance

# 

# Feature importance analysis identified customer balance movement as an important predictor of liquidity stress.

# 

# Other influential features included:

# 

# \- Recent and older average account balances.

# \- Changes in account balances.

# \- Deposit transaction values.

# \- Received transaction values.

# \- Withdrawal transaction patterns.

# 

# These findings show associations in the dataset and do not establish causation.

# 

# 9\. Threshold Selection

# 

# The classification threshold was adjusted from 0.50 to 0.55 after validation analysis.

# 

# At 0.55, the model achieved:

# 

# \- Accuracy: 83.83%

# \- Precision: 46.94%

# \- Recall: 60.00%

# \- F1 Score: 52.67%

# 

# This threshold improved precision and accuracy while reducing recall. The choice reflects a trade-off between identifying more at-risk customers and reducing false positive predictions.

# 

# 10\. Final Predictions

# 

# The final Random Forest pipeline was trained using the full training dataset and used to generate predictions for 30,000 test records.

# 

# Prediction distribution:

# 

# \- No predicted liquidity stress (Class 0): 24,116 customers (80.39%).

# \- Predicted liquidity stress (Class 1): 5,884 customers (19.61%).

# 

# The predictions were saved in `liquidity\_stress\_predictions.csv`.

# 

# \## 11. Project Files

# 

# | File | Description |

# |---|---|

# | `customerliquiditystress.ipynb` | Complete analysis and machine learning workflow |

# | `liquidity\_stress\_predictions.csv` | Final test dataset predictions |

# | `requirements.txt` | Required Python packages |

# | `README.md` | Project documentation |

# 

# \## 12. Limitations

# 

# \- The target variable is imbalanced, with fewer customers experiencing liquidity stress.

# \- The model shows some difference between training and validation performance.

# \- The classification threshold involves a precision-recall trade-off.

# \- The test dataset does not contain target labels, so its actual predictive performance could not be evaluated.

# \- Feature importance indicates predictive associations, not causal relationships.

# 

# \## 13. Conclusion

# 

# This project demonstrates how machine learning can be applied to customer financial behaviour to predict potential liquidity stress.

# 

# The Random Forest model provided the strongest overall validation performance among the evaluated models. Account balance movements and transaction patterns were important predictive features.

# 

# The results demonstrate the potential of predictive analytics to support early identification of customers who may be experiencing financial difficulties.

# 

# 

# Author: Daniel Fyafa

# 

# Project: Customer Liquidity Stress Prediction Using Machine Learning

