# Salifort Motors – Employee Turnover Prediction

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Logistic%20Regression-orange)
![Status](https://img.shields.io/badge/Project-Completed-success)

## Project Overview

This project was completed as part of the **Google Advanced Data Analytics Professional Certificate**.

The objective was to analyse employee data from Salifort Motors, identify patterns associated with employee turnover, and build a machine learning model to predict whether an employee might leave the company.

The ultimate business goal was to help HR improve employee retention, investigate workplace issues, and reduce recruitment and training costs.

## Business Problem

Employee turnover can create significant recruitment, training, and operational costs.

Salifort Motors wanted to understand:
- What factors are associated with employees leaving?
- Which employee characteristics are related to turnover?
- Can machine learning help identify potential retention concerns?

## Tools and Technologies

- **Programming:** Python
- **Data Analysis:** Pandas, NumPy
- **Visualisation:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Environment:** Jupyter Notebook
- **Model:** Logistic Regression

## Dataset Overview

The original dataset contained:
- 14,999 employee records
- 10 columns

After data cleaning:
- 3,008 duplicate records removed
- 11,991 records retained
- No missing values found

The target variable was `left`:
- `0` = Employee stayed
- `1` = Employee left

Nine independent variables were used as predictors.

## Project Workflow

1. Data loading and exploration
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature selection and One-Hot Encoding
5. Train-test split (80:20)
6. Logistic Regression model development
7. Model evaluation
8. Classification threshold experimentation
9. Business recommendations

## Exploratory Data Analysis – Key Findings

- Employees who left had a lower median satisfaction level (0.41) compared with employees who stayed (0.69).
- Employees who left had higher median monthly working hours (227 compared with 198).
- Departures were concentrated in low- and medium-salary categories.
- Sales had the highest number of departures, followed by technical and support departments.
- Satisfaction level had the strongest negative correlation with employee turnover (-0.35).

These findings represent associations and do not establish causation.

## Model Development

Two Logistic Regression models were developed:

1. Baseline Logistic Regression
2. Balanced Logistic Regression using `class_weight='balanced'`

The balanced model was introduced to address class imbalance because approximately 83.4% of employees stayed while 16.6% left.

## Model Evaluation

The preferred provisional model was the balanced Logistic Regression model using a classification threshold of 0.60.

| Metric | Result |
|---|---:|
| Accuracy | 82.8% |
| Precision | 48.8% |
| Recall | 75.4% |
| F1-score | 59.2% |
| ROC-AUC | 0.848 |

The threshold of 0.60 achieved the highest F1-score among the five thresholds tested.

**Important limitation:** Threshold selection was performed using the test dataset. A future version should use validation data to select the threshold and reserve the test dataset for final evaluation.

## Business Recommendations

Based on the analysis, the following recommendations were proposed:

- Conduct regular employee satisfaction surveys.
- Review workload distribution and working hours.
- Investigate compensation and salary fairness.
- Improve career development and promotion opportunities.
- Monitor employee retention across departments and tenure groups.

Model predictions should support HR investigations and human decision-making, not automatic employment decisions.

## Limitations and Future Improvements

- Compare Logistic Regression with Decision Tree and Random Forest models.
- Perform cross-validation and hyperparameter tuning.
- Select classification thresholds using validation data.
- Conduct formal multicollinearity and model-assumption checks.
- Evaluate model fairness across employee groups.
- Validate the model using new employee data.

## Project Files

- **Jupyter Notebook:** `Activity_Course 7 Salifort Motors project lab.ipynb`
- **Visualisations:** [`images/`](images/)

## Conclusion



This project analysed employee turnover at Salifort Motors using Python and machine learning.

Exploratory Data Analysis identified relationships between employee satisfaction, working hours, salary, project workload and employee turnover.

A class-weighted Logistic Regression model was developed to identify employees who may be at risk of leaving.

The selected model, using a classification threshold of 0.60, achieved:

- Accuracy: 82.8%
- Precision: 48.8%
- Recall: 75.4%
- F1-score: 59.2%
- ROC-AUC: 0.848

The analysis suggests that employee satisfaction, workload management, compensation and career development deserve attention when designing employee retention strategies.

The model should be used as a decision-support tool, not as a basis for automatic employment decisions. Further validation and monitoring would be required before real-world implementation.

**Tools & Technologies:** Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Logistic Regression, Jupyter Notebook.
## Exploratory Data Analysis (EDA)

### 1. Employee Turnover Distribution
![Employee Turnover](images/turnover_distribution.png)

### 2. Correlation Heatmap
![Correlation Heatmap](images/correlation_heatmap.png)

### 3. Satisfaction Level vs Employee Turnover
![Satisfaction](images/satisfaction_vs_turnover.png)

### 4. Average Monthly Hours vs Employee Turnover
![Monthly Hours](images/monthly_hours_vs_turnover.png)

### 5. Number of Projects vs Employee Turnover
![Projects](images/projects_vs_turnover.png)

### 6. Years at Company vs Employee Turnover
![Tenure](images/tenure_vs_turnover.png)

### 7. Salary Level vs Employee Turnover
![Salary](images/salary_vs_turnover.png)

### 8. Department vs Employee Turnover
![Department](images/department_vs_turnover.png)

### 9. Promotion vs Employee Turnover
![Promotion](images/promotion_vs_turnover.png)

### 10. Last Evaluation vs Employee Turnover
![Evaluation](images/evaluation_vs_turnover.png)

### 11. Outlier Detection
![Outlier Detection](images/outlier_detection.png)


This project demonstrates an end-to-end data analytics workflow, covering data cleaning, exploratory data analysis, feature preparation, machine learning, model evaluation, and business recommendations.

It demonstrates how data analytics and machine learning can support employee retention strategies and help organisations investigate workforce challenges.
