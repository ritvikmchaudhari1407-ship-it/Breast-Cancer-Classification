# Explainable Machine Learning for Early Breast Cancer Classification

## 📌 Project Overview

This project develops an Explainable Machine Learning (XAI) framework for classifying breast cancer diagnostic cases as **malignant or benign**.

Multiple machine learning classification algorithms were implemented and comparatively evaluated. Cross-validation and hyperparameter optimization were performed to identify the strongest candidate model. SHAP (SHapley Additive exPlanations) was then used to improve model interpretability by identifying the features contributing to global and individual predictions.

The project aims to demonstrate how machine learning can be combined with explainability techniques for biomedical classification problems.

---

## 🎯 Objectives

- Perform exploratory data analysis on breast cancer diagnostic data.
- Preprocess and standardize the input features.
- Develop and compare multiple classification algorithms.
- Evaluate models using clinically relevant performance metrics.
- Apply cross-validation for robust model evaluation.
- Perform hyperparameter optimization on selected models.
- Select a final candidate model based on cross-validated performance.
- Evaluate the final model on a held-out test set.
- Apply SHAP for global and individual-level model explainability.
- Analyze the sensitivity-specificity trade-off at different classification thresholds.

---

## 🧬 Dataset

The project uses the **Wisconsin Breast Cancer Diagnostic (WDBC)** dataset.

The dataset contains numerical features extracted from digitized images of breast mass fine-needle aspirates.

The features describe characteristics such as:

- Radius
- Texture
- Perimeter
- Area
- Smoothness
- Compactness
- Concavity
- Concave points
- Symmetry
- Fractal dimension

Multiple statistical measurements are available for these characteristics, resulting in **30 predictive features**.

### Target Classes

| Class | Meaning |
|------:|---------|
| 0 | Malignant |
| 1 | Benign |

---

## 🔬 Machine Learning Models

Six classification algorithms were evaluated:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Support Vector Machine (SVM)
4. Decision Tree
5. Random Forest
6. XGBoost

---

## ⚙️ Methodology

The overall workflow was:

```text
Dataset
   ↓
Data Inspection
   ↓
Exploratory Data Analysis
   ↓
Data Preprocessing
   ↓
Feature Scaling
   ↓
Train-Test Split
   ↓
Multiple Classification Models
   ↓
Cross-Validation
   ↓
Comparative Model Evaluation
   ↓
Hyperparameter Optimization
   ↓
Final Model Selection
   ↓
Held-Out Test Evaluation
   ↓
ROC / Precision-Recall Analysis
   ↓
SHAP Explainability
   ↓
Threshold Analysis
