# DA5401 Assignment 8: Ensemble Learning for Complex Regression  
**Name:** Ayush Kumar  
**Roll Number:** DA24S019  

## Overview
This assignment explores **ensemble learning techniques** for a complex regression problem using the **Bike Sharing Demand Dataset**. The task is to predict the total count of rented bikes (`cnt`) based on time, weather, and seasonal features.  

The notebook demonstrates the following:

1. **Data Preprocessing**
   - Feature engineering and cleaning
   - One-Hot Encoding of categorical variables
   - Scaling of numeric variables
   - Time-based train/test split

2. **Baseline Models**
   - Decision Tree Regressor
   - Linear Regression
   - Comparison using RMSE

3. **Ensemble Learning Techniques**
   - **Bagging Regressor**: Reduces variance by combining multiple Decision Trees
   - **Gradient Boosting Regressor**: Reduces bias by sequentially fitting weak learners
   - **Stacking Regressor**: Combines multiple base learners (KNN, Bagging, Gradient Boosting) with Ridge Regression as meta-learner

4. **Hyperparameter Tuning**
   - Bagging and Gradient Boosting were optimized using **Optuna** to improve predictive performance

5. **Evaluation**
   - RMSE calculated for all models
   - Comparative analysis table and conclusions

## Key Results

| Model                           | RMSE      |
|---------------------------------|-----------|
| Tuned Gradient Boosting Regressor | 59.07    |
| Stacking Regressor (Tuned Bases)  | 81.18    |
| Tuned Bagging Regressor           | 114.08   |
| Baseline Linear Regression        | 133.84   |
| Baseline Decision Tree            | 158.69   |

**Best Model:** Tuned Gradient Boosting Regressor, as it captures complex non-linear patterns and minimizes bias effectively.

**Insights:**
- Bagging effectively reduces variance but may not always outperform strong linear models.
- Gradient Boosting is highly effective for non-linear regression problems.
- Stacking leverages model diversity to improve generalization and robustness.

## Files Included
1. `code.ipynb` – Jupyter Notebook with all code, analysis, and visualizations.
2. `README.md` – This summary file.

## Submission
Ensure both files are included in your submission folder. The notebook is **self-contained and reproducible** with all preprocessing, training, and evaluation steps.
