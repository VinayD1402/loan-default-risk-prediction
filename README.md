# loan-default-risk-prediction
# Loan Default Risk Analysis and Prediction

## Project Overview
This project uses machine learning to analyse loan applicant information and predict potential loan defaults.

The project covers data cleaning, exploratory data analysis, feature engineering, model training, evaluation, explainability and prediction on new applicants.

## Domain
Banking | FinTech | Credit Risk Analytics

## Dataset
- Total records: 220
- Features: 14 input variables
- Target variable: `Default`
- 0 = Non-default
- 1 = Default

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib
- Scikit-learn
- SHAP
- Joblib
- Jupyter Notebook

## Project Workflow
1. Data loading and cleaning
2. Exploratory Data Analysis
3. Data preprocessing
4. Train-test split
5. Logistic Regression, Random Forest and Gradient Boosting
6. Cross-validation and hyperparameter tuning
7. Model evaluation using Accuracy, Precision, Recall, F1 and ROC-AUC
8. Threshold and business cost analysis
9. Feature importance and SHAP explainability
10. Model selection and saving
11. New applicant prediction

## Model Performance

| Model                | Accuracy|F1-score|ROC-AUC|
|---|---:|---:|---:
| Logistic Regression  | 77.27% | 66.67% | 0.752 |
| Random Forest        | 72.73% | 45.45% | 0.699 |
| Gradient Boosting    | 63.64% | 46.67% | 0.607 |

Logistic Regression was selected as the final model based on its overall evaluation results.

## Key Findings
- Credit Score and Existing Debt were consistently important features across models.
- Annual Income and Interest Rate were also influential.
- SHAP was used to explain individual model predictions.
- Logistic Regression provided the strongest overall test-set performance among the evaluated models.

## Model Limitations
- The dataset contains only 220 records.
- The test set contains only 44 records.
- Results may not generalize to real banking populations.
- Feature relationships do not establish causation.
- The model is not validated for real-world loan approval decisions.

## Disclaimer
This is an educational machine learning project. It must not be used as a real-world lending or credit approval system.

## Author
BCA Data Science and AI Student

## Future Improvements
- Evaluate using larger financial datasets.
- Explore advanced credit-risk modelling.
- Investigate graph-based financial fraud detection.
