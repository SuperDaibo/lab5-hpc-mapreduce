"# Machine-Learning-on-Credit-Card-Fraud-Detection" 

# Machine Learning for Credit Card Fraud Detection

This project explores advanced classification techniques to identify fraudulent transactions within highly imbalanced financial data. [cite_start]Developed by **Yibo Li (yl14489)** and **Jintong Li (jl13640)** as part of the NYU Master of Science in Data Science program[cite: 1, 2].

## 1. Introduction
[cite_start]Credit card fraud is a pervasive issue with tactics constantly evolving[cite: 4]. [cite_start]Vulnerable populations, particularly young adults and the elderly, are disproportionately targeted[cite: 5]. [cite_start]This project frames fraud detection as a critical challenge: identifying rare, adaptive patterns within a massive stream of legitimate transactions[cite: 6].

## 2. Why Machine Learning?
[cite_start]Simple rule-based systems (e.g., flagging transactions over $500) are easily bypassed and rely on static thresholds[cite: 8, 9]. Machine learning provides a more flexible and robust approach by:
* [cite_start]Learning complex and non-linear patterns from data[cite: 10].
* [cite_start]Analyzing behavioral patterns across transactions rather than fixed rules[cite: 11, 12].

## 3. Dataset Description
[cite_start]We use the Kaggle "Credit Card Fraud Detection" dataset[cite: 14].
* [cite_start]**Content:** Transactions by European cardholders in September 2013[cite: 15].
* [cite_start]**Stats:** 492 fraud cases out of 284,807 total transactions[cite: 15].
* [cite_start]**Features:** 31 total features, including 28 PCA-transformed components (V1-V28), transaction Time, and Amount[cite: 16, 17].

## 4. Methodology
[cite_start]We compare results against a baseline model that always predicts the majority class (99.8% accuracy, 0 recall)[cite: 19]. 

### Models Implemented:
* [cite_start]**Logistic Regression with Class Weighting:** Allows for mapped output between 0 and 1, weighting False Negatives more heavily to prioritize flagging fraud[cite: 22].
* [cite_start]**Kernel SVM (RBF):** Utilizes a higher-dimensional feature space to seek linear separability while allowing for "soft margin" mistakes[cite: 23, 25].
* [cite_start]**Gradient Boosting:** An ensemble method based on decision trees that handles non-linearity and provides feature importance extraction[cite: 26].

### Imbalance Handling:
* [cite_start]**SMOTE (Synthetic Minority Over-sampling Technique):** Applied to over-sample the minority class and improve model performance[cite: 29].
* [cite_start]**Probabilistic Thresholding:** Implementation of a custom decision system using a low threshold (instead of the standard 0.5) to maximize fraud sensitivity[cite: 30, 31].

## 5. Evaluation Metrics
[cite_start]Standard accuracy is inappropriate for this imbalanced dataset[cite: 33]. Our evaluation focuses on:
* [cite_start]**Recall:** The primary metric for ensuring fraud cases are captured[cite: 35].
* [cite_start]**Precision and F1-score:** To balance the trade-off between detecting fraud and avoiding False Positives[cite: 35, 41].

## 6. Business Objective
The goal is to optimize the trade-off between:
* [cite_start]**False Negatives:** Minimizing direct financial losses[cite: 39].
* [cite_start]**False Positives:** Maintaining customer trust by minimizing legitimate transaction declines[cite: 40].

## 7. Timeline (2026)
* [cite_start]**April 7:** Finish Preprocessing, Baseline model, and Logistic Regression[cite: 44].
* [cite_start]**April 14:** Finish Kernel SVMs and Gradient Boosting[cite: 45].
* [cite_start]**April 21:** Apply over-sampling (SMOTE) and complete visualizations[cite: 46].
* [cite_start]**April 28:** Final Report Writeup[cite: 47].