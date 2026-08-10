# Learning Notes


## BRFSS Overview
Behavioral Risk Factor Surveillance System (BRFSS) is the largest
continuously conducted health survey in the United States.

It is administered annually by the Centers for Disease Control and
Prevention (CDC) to collect information on health behaviors,
chronic diseases, preventive healthcare, and demographic characteristics.

The survey provides valuable data for epidemiological research,
population health surveillance, and healthcare policy development.

## Primary Versus Secondary Data
Primary data are collected directly from study participants.

Secondary data refer to existing datasets collected for another purpose.

In this project, the BRFSS dataset is considered secondary data because
the analysis is performed using publicly available survey data.


## Binary Outcome Variable
The target variable is Diabetes_binary.

0 = No diabetes

1 = Diabetes

This represents a binary classification problem.

## Class Imbalance
The prevalence of diabetes in this dataset is approximately 14%.

Because the outcome classes are not equally represented,
accuracy alone is not an appropriate evaluation metric.

Additional metrics such as Recall, Precision, F1-score,
ROC-AUC, and Confusion Matrix should also be considered.


## Key Takeaways
• Large population-based dataset.

• Publicly available healthcare data.

• Binary classification problem.

• No missing values.

• Class imbalance exists.

• Suitable for predictive modeling.
## Personal Reflection
This dataset reminds me of the national health surveys I worked with
during my public health research career.

Compared with SPSS and Stata workflows, Python provides a much more
flexible environment for data exploration, visualization, machine
learning, and reproducible research.

Although the analytical principles remain the same,
modern tools significantly improve efficiency and scalability.


## Personal Reflection
Today's Reflection

For the first time, I realized that exploratory data analysis is not
simply a collection of Python commands.

EDA is a systematic investigation that transforms raw healthcare data
into an understandable story before any statistical inference or
machine learning model is built.

## Notebook Organization

A professional Jupyter Notebook should follow a consistent structure:

1. Title
2. Objectives
3. Import Libraries
4. Visualization Settings
5. Load Dataset
6. Analysis
7. Interpretation
8. Summary

A consistent notebook structure improves readability, collaboration,
maintenance, and reproducibility.


## Choosing the Denominator in Crosstab Analysis

The interpretation of proportions depends on the denominator used.

- `normalize="columns"` describes the distribution of a risk factor within each
  diabetes-status group.
- `normalize="index"` describes the distribution of diabetes status within each
  risk-factor category.
- `normalize="all"` describes each cell as a proportion of the total sample.

The denominator must always match the analytical question. Misinterpreting the
denominator can lead to incorrect conclusions even when the code is technically
correct.

## Modifiable and Non-Modifiable Risk Factors

Modifiable risk factors are characteristics or behaviors that may be changed
through individual, clinical, or public health interventions. Examples include
physical activity, smoking, diet, and alcohol use.

Non-modifiable factors include characteristics such as age and biological sex.

A variable may be modifiable without necessarily being causal in a given
observational dataset. EDA identifies associations, while causal interpretation
requires stronger study designs and assumptions.

## Reverse Causation

Reverse causation occurs when the health outcome influences the exposure or
behavior being studied.

For example, respondents with diabetes may reduce alcohol intake, change their
diet, or become less physically active because of illness or disability.
Therefore, cross-sectional associations may not reflect the temporal sequence
between exposure and disease.

## Healthcare Access Variables

Healthcare access variables describe whether individuals can obtain,
afford, and use health services.

Important dimensions include:

- Healthcare coverage
- Preventive screening
- Financial barriers
- Continuity of care
- Diagnostic opportunity

These variables may influence both health outcomes and the probability that a
condition is detected and documented.

## Detection Bias

Detection bias occurs when the probability of identifying a disease differs
between population groups.

Individuals with more frequent healthcare contact may be more likely to undergo
screening and receive a diagnosis. As a result, an access-related variable may
appear associated with disease partly because it increases diagnostic
opportunity.

Detection bias should be considered when interpreting observational healthcare
data.

## Patient-Reported Outcomes (PROs)

Patient-reported outcomes (PROs) are health measures reported directly by
patients without interpretation by healthcare providers.

Examples include:

- General health
- Physical health
- Mental health
- Functional status
- Quality of life

PROs are increasingly used in healthcare analytics because they provide
valuable information beyond laboratory values and clinical diagnoses.

Many predictive models incorporate PRO variables to improve risk
stratification and patient-centered care.


## Definition

Feature engineering is the process of creating, transforming, or organizing
variables to improve analytical usefulness, model performance, and
interpretability.

## Clinical Interpretability

Derived features should have a defensible clinical, epidemiological, or
operational rationale rather than being created only because they improve
model performance.

## Continuous Versus Categorized Variables

Categorizing a continuous variable can improve communication but may reduce
information, statistical power, and predictive performance.

For this reason, the original continuous BMI variable is retained for modeling,
while BMI categories are used primarily for descriptive analysis and
visualization.

## Data Leakage

Data leakage occurs when information unavailable at prediction time, or
information from the test set, influences model training.

Operations such as scaling, imputation, feature selection, and resampling
should be fitted using training data only.

## Reproducibility

Raw data should remain unchanged. Feature-engineering decisions should be
documented and implemented through reproducible code.


## Descriptive Statistics Versus EDA

Exploratory data analysis is used to discover patterns, assess data quality,
and generate hypotheses.

Descriptive statistics systematically quantify the characteristics of a study
population using measures such as counts, percentages, means, medians, standard
deviations, and interquartile ranges.

## Analytical Sample Versus Population Estimate

A percentage calculated from an analytical dataset describes the available
sample.

Population-level estimates from complex surveys such as BRFSS generally require
survey weights, strata, and primary sampling-unit information.

Without these design variables, results should be described as unweighted sample
statistics rather than nationally representative prevalence estimates.

## Table 1

Table 1 is a structured summary of baseline or population characteristics,
often reported overall and stratified by an outcome or exposure group.

It typically includes:

- Mean and standard deviation
- Median and interquartile range
- Count and percentage
- Statistical comparison between groups

The choice of summary measure should reflect the variable type and distribution.

## Choosing Descriptive Statistics

Different variable types require different summary statistics.

Continuous variables are commonly summarized using:

- Mean ± Standard Deviation (SD)
- Median (Interquartile Range, IQR)

Mean is sensitive to skewed distributions and extreme values, whereas the median
is more robust.

Binary variables are summarized using counts and percentages.

Ordinal variables are often summarized using frequencies, percentages, or the
median because equal distances between categories cannot be assumed.

Selecting appropriate descriptive statistics is an important part of healthcare
research and clinical data analysis.

## Central Tendency

Mean

Median

Mode

## Variability

Standard deviation

Interquartile range

Range


## Describing Continuous Variables

Continuous variables are commonly summarized using the mean and standard
deviation when describing study populations.

When comparing two groups, differences in the mean may indicate
important clinical or epidemiological patterns.

Interpretation should focus on the magnitude and practical importance of
the difference rather than statistical significance alone.

## Prevalence Comparison

For binary variables coded as 0 and 1, multiplying the mean by 100
provides the prevalence (%).

Comparing prevalence between study groups is a standard descriptive
approach in epidemiology.

Ranking variables by absolute percentage difference helps identify
candidate predictors before statistical modeling.

## Descriptive Comparison

Descriptive statistics identify patterns and group differences but do not
establish causality.

Large differences suggest variables that may be important predictors,
but formal statistical testing and multivariable modeling are required
before drawing analytical conclusions.

## Self-reported Health Measures

Self-reported health variables are widely used in epidemiological
research because they capture perceived health status directly from
participants.

Although subjective, these measures have consistently been associated
with mortality, chronic disease burden, healthcare utilization, and
quality of life.

They complement objective clinical measurements rather than replace
them.

## Social Determinants of Health (SDOH)

Social determinants of health are the non-medical conditions that
influence health outcomes.

Education, income, employment, housing, and access to healthcare affect
health behaviors, disease risk, healthcare utilization, and life
expectancy.

These variables are frequently included in public health predictive
models because they capture important contextual information beyond
clinical measurements.
## Age as a Risk Factor

Age is considered a non-modifiable risk factor.

Unlike obesity or hypertension, age itself cannot be changed.

However, increasing age reflects longer cumulative exposure to metabolic,
behavioral, and environmental risk factors that contribute to chronic
disease development.

## Choosing Statistical Tests

Continuous variables

• Independent t-test when assumptions are satisfied.

• Mann–Whitney U test when distributions are non-normal or heavily skewed.

Binary variables

• Chi-square test.

Ordinal variables

• Mann–Whitney U test because equal distances between categories cannot
be assumed.

## Skewness

Skewness measures the asymmetry of a distribution.

Approximately:

- 0 → symmetric
- Positive → right-skewed
- Negative → left-skewed

Large positive skewness indicates a long right tail.

## Kurtosis

Kurtosis describes the heaviness of distribution tails relative to the
normal distribution.

Higher kurtosis suggests more extreme observations.

## Central Limit Theorem (CLT)

For sufficiently large sample sizes, the sampling distribution of the
sample mean approaches a normal distribution regardless of the shape of
the underlying population distribution.

Consequently, the independent t-test is generally robust to moderate
violations of normality in very large datasets.

## Statistical Significance versus Practical Significance

A p-value indicates whether an observed difference is unlikely to have
occurred by chance under the null hypothesis.

However, statistical significance does not indicate the magnitude or
importance of the difference.

Effect size measures, such as Cohen's d, quantify the practical
importance of observed differences.

Large datasets often produce extremely small p-values even when
differences are clinically trivial.

## Welch's t-test

Welch's t-test compares the means of two independent groups without
assuming equal variances.

It is generally preferred over the classical Student's t-test when group
variances may differ or sample sizes are unequal.

## Cohen's d

Cohen's d is a standardized measure of effect size.

General interpretation:

- 0.20 → Small
- 0.50 → Medium
- 0.80 → Large

Unlike the p-value, Cohen's d is much less influenced by sample size and
therefore provides a better indication of practical importance.

## Chi-square Test

The Chi-square test evaluates whether two categorical variables are
statistically associated.

It compares observed frequencies with the frequencies expected if the
variables were independent.

The test does not indicate the strength of the association.

Therefore, an effect size should also be reported.


## Cramer's V

Cramer's V measures the strength of association between categorical
variables.

General interpretation:

0.10 → Small

0.30 → Moderate

0.50 → Strong

Unlike the Chi-square statistic, Cramer's V is relatively independent of
sample size.

## Why Report Effect Size?

Large healthcare datasets frequently produce extremely small p-values.

Reporting only statistical significance may therefore exaggerate the
importance of trivial differences.

Effect size measures quantify the strength of an association and provide
more meaningful information for interpretation and decision-making.


### Continuous Variables

BMI demonstrated a statistically significant difference between diabetes and non-diabetes groups.

- p < 0.001
- Cohen's d = 0.60
- Medium practical effect

This indicates that BMI is likely to remain an important predictor in the predictive model.

---

### Binary Variables

The strongest associations were:

1. HighBP
2. Poor_General_Health
3. HighChol
4. HeartDiseaseorAttack
5. Frequent_Physical_Distress

All variables reached statistical significance due to the large sample size, but only cardiometabolic variables demonstrated meaningful association strength.
