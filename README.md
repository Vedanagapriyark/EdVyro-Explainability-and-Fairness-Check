# PageLeaf Customer Churn: Explainability & Fairness Analysis

## Project Overview

This project focuses on understanding and evaluating a machine learning model developed to predict customer churn for PageLeaf, a fictional e-book subscription platform.

Building on the churn prediction model developed in Task 2, this project applies explainability techniques and group-level fairness checks to understand the model's predictions, examine individual customer risk profiles, and evaluate performance across different customer segments.

## Objectives

- Identify the most influential features affecting churn predictions.
- Explain individual customer churn-risk predictions.
- Evaluate model performance across different regions and subscription plans.
- Compare recall and false-positive rates across customer groups.
- Identify potential performance differences and recommend improvements.

## Model and Methodology

The tuned Logistic Regression model from Task 2 was reused for this analysis.

**Model configuration:**
- Algorithm: Logistic Regression
- Hyperparameter tuning: GridSearchCV
- Best regularization parameter (C): 0.1
- Class weighting: Balanced
- Cross-validation: Stratified 5-Fold
- Train-test split: 80:20
- Random state: 42

**Data preprocessing:**
- Median imputation for missing numerical values.
- Standard scaling for numerical features.
- Most-frequent imputation for categorical features.
- One-hot encoding for categorical variables.
- Exclusion of the customer ID column.

## Explainability Analysis

Permutation Feature Importance was used to identify the features that contributed most to the model's predictive performance.

### Top 5 Important Features

| Rank | Feature | Importance |
|---|---|---:|
| 1 | app_rating | 0.0924 |
| 2 | books_read_last_30d | 0.0368 |
| 3 | autopay | 0.0277 |
| 4 | tenure_months | 0.0144 |
| 5 | days_since_last_login | 0.0095 |

The results indicate that customer satisfaction and engagement-related features play an important role in predicting churn.

*Note: Permutation importance measures predictive usefulness, not causation.*

## Individual Customer Risk Analysis

Three customer profiles were examined to understand different prediction outcomes.

| Customer | Risk Category | Churn Probability |
|---|---|---:|
| 491 | High Risk | 95.60% |
| 384 | Low Risk | 3.97% |
| 157 | Borderline Risk | 49.93% |

Customer profiles were compared against the average numerical feature values of churners and stayers to provide a simple interpretation of their risk predictions.

## Group Fairness Evaluation

Model performance was evaluated across regions and subscription plans using recall and false-positive rate.

### Region-wise Results

| Region | Group Size | Recall | False Positive Rate |
|---|---:|---:|---:|
| East | 46 | 0.600 | 0.194 |
| North | 37 | 0.867 | 0.273 |
| South | 36 | 0.800 | 0.419 |
| West | 41 | 0.571 | 0.259 |

### Plan-wise Results

| Plan | Group Size | Recall | False Positive Rate |
|---|---:|---:|---:|
| Basic | 72 | 0.710 | 0.341 |
| Premium | 37 | 0.500 | 0.129 |
| Standard | 51 | 0.750 | 0.359 |

### Key Observations

- North recorded the highest region-wise recall.
- West recorded the lowest region-wise recall.
- South had the highest region-wise false-positive rate.
- Standard had the highest plan-wise recall.
- Premium had the lowest plan-wise recall and false-positive rate.

These differences indicate that model performance varies across customer segments. However, the relatively small group sizes mean that the results should be interpreted cautiously.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Google Colab
- GitHub

## Disclaimer

PageLeaf is a fictional platform, and this project uses sample data for educational purposes. The analysis does not establish causal relationships or guarantee real-world customer behaviour.
