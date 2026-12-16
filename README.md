# Credit Scoring Model
CodeAlpha Machine Learning Internship, Task 1

## Objectives
It predicts whether a person is a good or bad credit risk using their past financial data (binary classification).

## Dataset
German Credit Data (OpenML/UCI): 1,000 people, 20 features, 70% good and 30% bad credit.

## Methodology
1. Explored the data and checked for missing values and class imbalance
2. Encoded categorical features using one-hot encoding
3. Split the data 80/20 (train/test) using stratification
4. Scaled features with standardisation with Logistic Regression
5. Trained three models: Logistic Regression, Decision Tree, Random Forest
6. Evaluated with Precision, Recall, F1-score, confusion matrix and ROC-AUC

## Results
| Model | ROC-AUC |
| --- | --- |
| Logistic Regression | 0.756 |
| Decision Tree | 0.716 |
| Random Forest | 0.772 |

Random Forest Performed best on this test set.

## Top Features
The Random Forest most important features  were:
**Credit Amount**: how much the person is borrowing
**Duration**: the length of the loan in months
**Age**: the age of the applicant

## Tools
Python, pandas, scikit-learn, Google Colab
