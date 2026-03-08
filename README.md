# Kaggle HR Analytics – Job Change Prediction

## Overview
This project analyzes the Kaggle competition:

HR Analytics – Job Change of Data Scientists

The objective is to predict whether an employee is likely to look for a new job based on demographic and career-related variables.

Evaluation metric: ROC-AUC  
Problem Type: Binary Classification  

Public Score achieved: 0.6682

---

## Dataset

Source:  
https://www.kaggle.com/competitions/hr-analytics-job-change-of-data-scientists

Files used:
- `train.csv` – training dataset  
- `test.csv` – test dataset  
- `sample_submission.csv` – submission format template
- Submission format : enrollee_id , target


Note:  
Raw data are not included in this repository due to Kaggle competition rules.

---

## Method

A logistic regression model was implemented using **Stata**.

Key features included:
- city development index  
- training hours  
- experience  
- education level  
- company size  
- last new job timing  

To improve model usability, the **experience variable was converted to numeric form**.

Example transformation:
- <1 → 0、20 → 21

This allows the regression model to treat work experience as a continuous predictor.

---

## Key Findings

### 1. Experience is a strong predictor
Employees with lower experience levels show a higher probability of searching for a new job.

### 2. Training hours are associated with mobility
Individuals participating in more training tend to have higher job mobility.

### 3. Model performance

Public ROC-AUC: **0.6682**

This model provides a baseline classification performance using interpretable logistic regression.

---

## Tools

- Stata 19.5 BE  
- Kaggle platform

---

## Reproducibility

The full analysis pipeline is available in:
 `analysis.do`

 
Steps:

1. Load training dataset  
2. Perform feature engineering (experience variable conversion)  
3. Estimate logistic regression model  
4. Apply the model to test data  
5. Generate Kaggle submission file

---

## Repository Structure
- analysis.do
- README.md
---

## Author
T.Tohru
