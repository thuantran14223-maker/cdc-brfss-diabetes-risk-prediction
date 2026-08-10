# Data Dictionary

## Project Information

**Diabetes Risk Prediction Using CDC BRFSS 2015 Data**

Dataset derived from the CDC Behavioral Risk Factor Surveillance System (BRFSS) 2015.

---


## Variable Classification

To improve data understanding and support feature engineering, the variables are grouped into clinically meaningful categories.

| Category | Variables |
|----------|-----------|
| Outcome | Diabetes_binary |
| Cardiometabolic Risk Factors | HighBP, HighChol, BMI, Stroke, HeartDiseaseorAttack |
| Lifestyle Factors | Smoker, PhysActivity, Fruits, Veggies, HvyAlcoholConsump |
| Healthcare Access | CholCheck, AnyHealthcare, NoDocbcCost |
| Self-Reported Health Status | GenHlth, MentHlth, PhysHlth, DiffWalk |
| Demographic & Socioeconomic Factors | Sex, Age, Education, Income |

---

The above classification is intended to facilitate exploratory data analysis, feature engineering, model interpretation, and communication of findings from a healthcare perspective.

---

## Analytical Framework

This project analyzes diabetes risk factors using six major domains:

1. Outcome
2. Cardiometabolic Risk Factors
3. Lifestyle Behaviors
4. Healthcare Access
5. Self-Reported Health Status
6. Demographic & Socioeconomic Factors

This framework guides the exploratory data analysis, feature engineering, statistical interpretation, and predictive modeling throughout the project.

### Rationale for Variable Classification

The predictor variables were grouped into clinically meaningful domains
based on principles commonly used in epidemiology, population health,
and healthcare analytics.

This organization improves interpretability, supports structured
exploratory data analysis, and facilitates communication of findings to
clinical and non-technical stakeholders.

## Variable Definitions

### 1. Diabetes_binary

| Item | Description |
|------|-------------|
| Variable | Diabetes_binary |
| Type | Binary Outcome |
| Data Type | Categorical (Binary) |
| Coding | 0 = No Diabetes, 1 = Diabetes |
| Description | Indicates whether the respondent has diabetes. This is the target variable for prediction. |
| Healthcare Interpretation | Diabetes is a major chronic disease associated with cardiovascular disease, kidney disease, blindness, and premature mortality. |
| Modeling Relevance | Target variable (Outcome) |

### 2. HighBP

| Item | Description |
|------|-------------|
| Variable | HighBP |
| Type | Binary Predictor |
| Coding | 0 = No, 1 = Yes |
| Description | History of high blood pressure. |
| Healthcare Interpretation | Hypertension frequently coexists with diabetes and metabolic syndrome. It is an important cardiovascular risk factor. |
| Modeling Relevance | Strong predictor of diabetes risk. |

### 3. HighChol

| Item | Description |
|------|-------------|
| Variable | HighChol |
| Type | Binary Predictor |
| Coding | 0 = No, 1 = Yes |
| Description | History of high cholesterol. |
| Healthcare Interpretation | Dyslipidemia is commonly associated with insulin resistance and increased cardiometabolic risk. |
| Modeling Relevance | Important metabolic risk factor. |

### 4. CholCheck

| Item | Description |
|------|-------------|
| Variable | CholCheck |
| Type | Binary Predictor |
| Coding | 0 = No, 1 = Yes |
| Description | Cholesterol checked within the past five years. |
| Healthcare Interpretation | Reflects preventive healthcare utilization and health awareness. |
| Modeling Relevance | May indirectly indicate healthcare access and preventive behavior. |

### 5. BMI

| Item | Description |
|------|-------------|
| Variable | BMI |
| Type | Continuous Predictor |
| Unit | kg/m² |
| Description | Body Mass Index. |
| Healthcare Interpretation | BMI is one of the strongest predictors of obesity and diabetes risk. Higher BMI is associated with insulin resistance and metabolic dysfunction. |
| Modeling Relevance | Expected to be one of the most influential predictors. |

### 6. Smoker

| Item | Description |
|------|-------------|
| Variable | Smoker |
| Type | Binary Predictor |
| Coding | 0 = No, 1 = Yes |
| Description | Lifetime smoking history. |
| Healthcare Interpretation | Smoking contributes to cardiovascular disease and may increase diabetes risk through chronic inflammation. |
| Modeling Relevance | Lifestyle-related predictor. |

### 7. Stroke

| Item | Description |
|------|-------------|
| Variable | Stroke |
| Type | Binary Predictor |
| Coding | 0 = No, 1 = Yes |
| Description | Previous diagnosis of stroke. |
| Healthcare Interpretation | Indicates existing vascular disease and elevated cardiometabolic risk. |
| Modeling Relevance | Reflects disease burden and chronic health status. |

## Data Type Considerations

Although all variables are stored as `float64` in the CSV file, they do not
represent the same conceptual data type.

- `Diabetes_binary` and most yes/no indicators are binary categorical variables.
- `Age`, `Education`, `Income`, and `GenHlth` are ordinal categorical variables.
- `MentHlth` and `PhysHlth` are discrete count variables.
- `BMI` is treated as a numeric variable.
- The stored pandas data type should therefore not be confused with the
  statistical or epidemiological type of a variable.

Correct identification of variable types is important because it determines
the appropriate descriptive statistics, visualizations, statistical tests,
encoding methods, and model interpretation.

## Source Documentation

Variable interpretation should be checked against the original CDC BRFSS 2015 documentation stored in `docs/references/`:

- `BRFSS_2015_Codebook.pdf`
- `2015_Calculated_Variables_Version4_08_10_17-508c.pdf`
- `2015 BRFSS Overview.pdf`

See `References.md` for a concise description of each source.
