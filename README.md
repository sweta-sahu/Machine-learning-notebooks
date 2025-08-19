# Machine Learning Notebooks

This repository contains a collection of Jupyter Notebooks demonstrating various regression techniques, preprocessing methods, and model training approaches. Each notebook is designed to be self-contained and includes both theoretical explanations and hands-on Python implementations.

---

## Contents

### 1. Data Analysis & Preprocessing (`data_analysis_preprocessing.ipynb`)
- **Objective:** Prepare raw datasets for machine learning models.
- **Topics Covered:**
  - Data loading and inspection (pandas, NumPy).
  - Handling **missing values** (drop, fill, interpolation).
  - Encoding categorical variables (**label encoding, one-hot encoding**).
  - Feature scaling (**min-max normalization, standardization**).
  - Exploratory Data Analysis (**correlations, distributions, pair plots**).
  - Outlier detection and treatment.
- **Outcome:** A clean and well-structured dataset ready for regression and classification models.

---

### 2. Elastic Net Regression using Gradient Descent (`elastic_net_regression_using_gradient_descent.ipynb`)
- **Objective:** Implement Elastic Net regression from scratch using gradient descent optimization.
- **Key Concepts:**
  - Combines **L1 penalty (Lasso)** and **L2 penalty (Ridge)** into a single model.
  - Gradient descent optimization for updating coefficients.
  - Trade-off between sparsity (feature selection) and coefficient shrinkage.
- **Topics Covered:**
  - Derivation of the Elastic Net cost function.
  - Implementation of gradient descent with regularization.
  - Hyperparameter tuning: `alpha` (regularization strength) and `l1_ratio` (balance between Lasso and Ridge).
  - Visualization of loss convergence during training.
- **Outcome:** Understanding of how Elastic Net mitigates limitations of Lasso and Ridge individually.

---

### 3. Linear and Ridge Regressions using OLS (`linear_and_ridge_regressions_using_ols.ipynb`)
- **Objective:** Compare Ordinary Least Squares (OLS) regression with Ridge regression.
- **Key Concepts:**
  - **OLS Linear Regression:** Fits a line by minimizing the sum of squared residuals.
  - **Ridge Regression:** Adds L2 penalty to prevent overfitting and reduce variance.
- **Topics Covered:**
  - Analytical derivation of OLS solution.
  - Implementation using both closed-form solution and scikit-learn.
  - Ridge regression derivation with matrix operations.
  - Comparison of model performance under different regularization strengths.
  - Effect of multicollinearity and how Ridge helps stabilize coefficients.
- **Outcome:** Ability to differentiate when to use OLS vs Ridge regression in practice.

---

### 4. Logistic Regression using Gradient Descent (`logistic_regression_using_gradient_descent.ipynb`)
- **Objective:** Build logistic regression from scratch using gradient descent.
- **Key Concepts:**
  - Logistic regression for binary classification problems.
  - **Sigmoid function** for mapping linear predictions to probabilities.
  - **Log-loss (cross-entropy loss)** as cost function.
- **Topics Covered:**
  - Derivation of gradient for logistic regression.
  - Implementation of batch gradient descent.
  - Training loop with cost monitoring and convergence criteria.
  - Decision boundary visualization.
  - Comparison with scikit-learn’s logistic regression.
- **Outcome:** Strong understanding of classification using logistic regression and optimization techniques.

---

## Project Structure

- `data_analysis_preprocessing.ipynb`: Data analysis and preprocessing of the penguin dataset.
- `linear_and_ridge_regressions_using_ols.ipynb`: Linear and Ridge Regressions using OLS.
- `logistic_regression_using_gradient_descent.ipynb`: Logistic Regression using Gradient Descent.
- `elastic_net_regression_using_gradient_descent.ipynb`: Elastic Net Regression using Gradient Descent.
- `dataset/`: Directory containing the datasets used in the notebooks.

---

## Usage

To run any of the notebooks, you can use **Jupyter Notebook** or **JupyterLab**.  
Make sure to have the datasets in the correct directory as specified in the notebooks.

### Install Required Packages

You can install all dependencies using:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

---
