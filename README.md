# UC Berkeley AI/ML Professional Certificate - Assignment 17.1: Comparing Classifiers

## Project Overview
This project analyzes the **UCI Bank Marketing Dataset** to predict whether a client will subscribe to a term deposit. The goal is to help a Portuguese bank improve the efficiency of its telemarketing campaigns.

## Business Objective
Improve the success rate of telemarketing campaigns by identifying high-potential customers, reducing wasted calls, and increasing term deposit subscriptions.

## Dataset
- Source: UCI Machine Learning Repository
- File: `bank-additional-full.csv`
- Records: 41,188
- Target: `y` (yes/no subscription) — highly imbalanced (~88.7% "no")

## Features Used
**Bank Client Information**:
- `age`, `job`, `marital`, `education`, `default`, `housing`, `loan`
- Plus `contact` (highly predictive campaign feature)

## Models Compared
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Support Vector Machine (SVM)

## Key Results (After Tuning)

| Model                | Best CV F1 | Test Accuracy | Final Train Time (s) |
|----------------------|------------|---------------|----------------------|
| Logistic Regression  | 0.0000     | 0.8874        | 0.151                |
| **KNN**              | **0.1479** | 0.8628        | 0.024                |
| Decision Tree        | 0.1331     | 0.8649        | 0.082                |
| SVM                  | 0.0121     | 0.8869        | 4.463                |

**Best Model**: **KNN** (highest F1-score)

## Key Insights from Exploratory Data Analysis

- Cellular contact has significantly higher success rate
- Customers with housing loans and university education respond better
- Young (18-29) and senior (60+) customers are more likely to subscribe

## Recommendations
- Deploy the tuned KNN model to prioritize high-probability leads
- Focus campaigns on customers with housing loans, higher education, and cellular contact
- Use the model to reduce wasted calls and increase campaign ROI

## Repository Contents
- `notebooks/Assignment_17.1_Comparing_Classifiers.ipynb` → Main Jupyter Notebook
- `data/bank-additional-full.csv` → Dataset
- `README.md` → This file

## Tools & Libraries
- Python, pandas, scikit-learn, matplotlib, seaborn
