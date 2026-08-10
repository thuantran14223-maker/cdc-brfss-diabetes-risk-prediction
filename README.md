# Diabetes Risk Prediction Using CDC BRFSS 2015

An end-to-end healthcare data analytics and machine learning project that predicts diabetes risk using the CDC Behavioral Risk Factor Surveillance System (BRFSS) 2015 dataset.

**Technologies:** Python • Pandas • NumPy • Scikit-learn • Matplotlib • SQLite • Tableau Public

## Project Overview

Diabetes is one of the leading chronic diseases worldwide and represents a major public health challenge due to its long-term complications and substantial healthcare costs. Early identification of individuals at high risk for diabetes can support preventive interventions, improve health outcomes, and optimize healthcare resource allocation.

This project develops and evaluates machine learning models to predict diabetes risk using the **CDC Behavioral Risk Factor Surveillance System (BRFSS) 2015** dataset. The project follows a complete end-to-end healthcare analytics workflow, including data preparation, exploratory data analysis, feature engineering, statistical testing, predictive modeling, model evaluation, and interpretation of results.

Two classification models were developed and compared:

- Logistic Regression (baseline interpretable model)
- Random Forest (ensemble machine learning model)

The project emphasizes reproducibility, model interpretability, and practical application in public health and preventive medicine.

## Business Problem

Healthcare organizations increasingly rely on data-driven approaches to identify individuals at elevated risk of chronic diseases.

The objective of this project is to determine whether demographic, behavioral, and clinical variables collected through routine public health surveys can be used to accurately predict diabetes status.

Reliable prediction models may support:

- Early risk identification
- Population health management
- Preventive interventions
- Public health planning
- Efficient allocation of healthcare resources


## Project Objectives

The primary objectives of this project are:

- Develop an end-to-end machine learning workflow for diabetes risk prediction.
- Explore relationships between demographic, behavioral, and clinical risk factors.
- Perform statistical analyses to identify significant associations.
- Compare Logistic Regression and Random Forest models.
- Interpret model outputs from both clinical and public health perspectives.
- Demonstrate reproducible healthcare analytics using Python.

## Dataset

**Source**

CDC Behavioral Risk Factor Surveillance System (BRFSS) 2015

The BRFSS is the largest continuously conducted health survey in the United States and collects information on health-related risk behaviors, chronic conditions, and preventive health practices.

**Dataset Summary**

| Item | Value |
|------|------:|
| Observations | 253,680 |
| Target Variable | Diabetes_binary |
| Predictor Variables | 21 |
| Data Type | Cross-sectional survey |

## Project Workflow

The project follows a structured end-to-end healthcare analytics workflow.

```text
Raw BRFSS Data
        │
        ▼
Data Cleaning
        │
        ▼
Exploratory Data Analysis (EDA)
        │
        ▼
Feature Engineering
        │
        ▼
Statistical Analysis
        │
        ▼
Machine Learning
(Logistic Regression & Random Forest)
        │
        ▼
Model Evaluation
        │
        ▼
Model Interpretation
        │
        ▼
Clinical & Public Health Insights
```

This workflow demonstrates the complete lifecycle of a healthcare data analytics project, from raw survey data to actionable insights for public health decision-making.


## Exploratory Data Analysis

Exploratory data analysis was performed to understand the characteristics of the dataset and identify important relationships between diabetes status and potential risk factors.

Key analyses included:

- Distribution of demographic characteristics
- BMI distribution by diabetes status
- General health status
- Hypertension prevalence
- High cholesterol prevalence
- Physical activity
- Smoking status
- Age group distribution

The exploratory analysis identified several variables strongly associated with diabetes and guided subsequent feature engineering and statistical analysis.

## Feature Engineering

Several variables were transformed to improve interpretability and facilitate subsequent analyses.

Feature engineering included:

- Age grouped into clinically meaningful categories
- BMI categorized using CDC definitions
- General health recoded into ordered categories
- Behavioral variables standardized
- Binary indicators prepared for modeling

All engineered variables were validated before model development to ensure consistency and reproducibility.

## Statistical Analysis

Statistical analyses were performed to evaluate associations between diabetes status and selected predictors.

Methods included:

- Independent t-test
- Chi-square test of independence
- Effect size estimation (Cohen's d)

The analyses demonstrated statistically significant differences between participants with and without diabetes for multiple demographic, behavioral, and clinical variables.

These findings supported inclusion of the selected predictors in the machine learning models.

## Machine Learning Models

Two supervised machine learning algorithms were developed and compared to predict diabetes status.

### Logistic Regression

Logistic Regression was selected as the baseline model because of its simplicity, interpretability, and widespread use in healthcare research. The model estimates the probability of diabetes while providing interpretable relationships between predictors and the outcome.

### Random Forest

Random Forest was implemented to capture nonlinear relationships and interactions among predictors. By combining multiple decision trees, the model improves predictive performance and reduces the risk of overfitting.

Both models were trained using the same training and testing datasets to ensure a fair comparison.

## Model Performance

Model performance was evaluated using multiple classification metrics.


| Metric | Logistic Regression | Random Forest |
|:-------|--------------------:|--------------:|
| Accuracy | 0.862 | 0.732 |
| Precision | 0.517 | 0.313 |
| Recall | 0.158 | 0.770 |
| F1-score | 0.242 | 0.445 |
| ROC-AUC | 0.819 | 0.824 |

### Model Comparison

Logistic Regression served as an interpretable baseline and achieved higher Accuracy and Precision.

Random Forest substantially improved Recall and F1-score, identifying a larger proportion of diabetes cases at the expense of lower overall Accuracy and Precision. Both models demonstrated similar ROC-AUC. Depending on the application, this trade-off may be desirable for population screening, where missing true diabetes cases may be more consequential than generating additional false positives.

![ROC Curve](docs/images/roc_curve.png)


## Feature Importance

Random Forest feature importance analysis identified **General Health** as the most influential predictor, followed by **High Blood Pressure, Body Mass Index (BMI), Age, and High Cholesterol**.

These findings are consistent with well-established clinical knowledge regarding diabetes risk factors.

## Key Findings

Major findings from this project include:

- Diabetes prevalence increased substantially with age.
- Higher BMI was strongly associated with diabetes.
- Individuals with hypertension had a considerably higher prevalence of diabetes.
- Poor self-reported general health was associated with increased diabetes risk.
- Logistic Regression provided an interpretable baseline model suitable for healthcare applications.
- Random Forest substantially improved Recall and F1-score, while Logistic Regression achieved higher Accuracy and Precision; both models demonstrated similar ROC-AUC.


## Tableau Dashboard

An interactive Tableau Public visualization was developed to communicate the descriptive analytics and machine learning findings to a broader audience.

### Dashboard 1 — Diabetes Risk Factors Overview

Explores diabetes prevalence across age, BMI, hypertension, and physical activity groups.

### Dashboard 2 — Machine Learning Model Evaluation

Summarizes Random Forest feature importance and compares model performance between Logistic Regression and Random Forest.

### Story

The Tableau Story connects the descriptive analysis and machine learning results into a two-part narrative:

1. Understanding Diabetes Risk Factors
2. Predicting Diabetes Risk with Machine Learning

**View the interactive dashboard:** [View Interactive Tableau Dashboard](https://public.tableau.com/app/profile/thuan.tran6584/viz/DiabetesRiskPredictionUsingCDCBRFSS2015/Dashboard1)

## Clinical Interpretation

The identified risk factors are consistent with established evidence from epidemiological and clinical studies.

The results suggest that routinely collected demographic, behavioral, and clinical information can support early identification of individuals at elevated risk for diabetes.

Although the models are not intended for clinical diagnosis, they may serve as decision-support tools for preventive health programs and population health management.


## Public Health Implications

Potential public health applications include:

- Population risk stratification
- Community screening programs
- Preventive health interventions
- Health promotion initiatives
- Resource allocation for chronic disease prevention

This project demonstrates how public health survey data can be translated into actionable insights through data analytics and machine learning.


## Project Structure

```
cdc-brfss-diabetes-risk-prediction/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── docs/
│   ├── images/
│   ├── Learning_Notes.md
│   ├── Interview_Playbook.md
│   └── ...
│
├── models/
│   ├── logistic_regression_model.pkl
│   ├── random_forest_model.pkl
│   ├── standard_scaler.pkl
│   ├── feature_names.pkl
│   ├── logistic_predictions.csv
│   ├── random_forest_feature_importance.csv
│   └── model_comparison.csv
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_eda.ipynb
│   ├── 03_feature_engineering.ipynb
│   ├── 04_descriptive_statistics.ipynb
│   ├── 04A_statistical_testing.ipynb
│   ├── 05_logistic_regression.ipynb
│   ├── 06_model_evaluation.ipynb
│   ├── 07_random_forest.ipynb
│   ├── 08_model_interpretation.ipynb
│   └── 09_project_summary.ipynb
│
├── tableau/
├── README.md
└── requirements.txt
```

## Skills Demonstrated

- Python
- Pandas
- NumPy
- Scikit-learn
- Logistic Regression
- Random Forest
- Feature Engineering
- Statistical Analysis
- Machine Learning Evaluation
- ROC Curve Analysis
- Confusion Matrix Interpretation
- Feature Importance Analysis
- Data Visualization
- Tableau
- Dashboard Design
- Data Storytelling
- Healthcare Data Analytics
- Public Health Analytics


## Future Improvements

Possible future enhancements include:

- Cross-validation and hyperparameter tuning for more robust model evaluation
- Advanced model explainability techniques such as SHAP
- External validation using an independent dataset


## Author

**Thuan Tran**

MD | MPH | Healthcare Data Analyst

- LinkedIn: https://www.linkedin.com/in/thuan-tran-10b3752b6/
- GitHub: https://github.com/thuantran14223-maker
- Tableau Public: https://public.tableau.com/app/profile/thuan.tran6584


## Acknowledgments

Data source:

- Centers for Disease Control and Prevention (CDC)
- Behavioral Risk Factor Surveillance System (BRFSS) 2015

This project was created for educational and portfolio purposes.


