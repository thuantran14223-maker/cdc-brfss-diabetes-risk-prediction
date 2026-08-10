# Interview Playbook

> "A good analyst does not memorize answers. A good analyst understands the reasoning behind every analytical decision."


## Notebook 02
Q:
What was the most important finding during EDA?

A:

General Health showed the strongest correlation with diabetes,
highlighting the importance of self-reported health status as a
summary indicator of chronic disease burden.

## Notebook 03
Q:
Why did you create BMI_Category?

A:

BMI_Category improves communication and dashboard visualization using
standard WHO categories.

However, I retained continuous BMI for modeling because categorizing a
continuous variable may reduce predictive information.

### Interview Insight

When describing continuous variables, I compare the mean and median to
assess potential skewness before selecting an appropriate statistical test.

If the distribution is highly skewed, I would consider reporting the
median and IQR and using a non-parametric test rather than relying only
on the mean and standard deviation.

## Notebook 04
Q:
Why did you compare Mean and Median?

A:

Comparing the mean and median provides a quick assessment of possible
distributional skewness.

This helps determine whether parametric or non-parametric statistical
methods may be more appropriate.

### Interview Insight

Rather than simply reporting that BMI was higher among respondents with
diabetes, I interpreted the result in a clinical context.

The average BMI in the diabetes group exceeded the obesity threshold,
suggesting that obesity is not only statistically associated with
diabetes but also clinically meaningful.

When presenting descriptive statistics, I always try to connect numerical
results with their real-world healthcare implications.

## 4.3 Binary Variables Comparison
### Interview Insight

During descriptive analysis, I ranked binary predictors by prevalence
difference between respondents with and without diabetes.

This helped identify clinically meaningful variables before building
predictive models and provided an intuitive understanding of the dataset
beyond correlation coefficients alone.

### Interview Insight

During descriptive analysis, I ranked binary variables by prevalence
difference rather than relying solely on correlation coefficients.

This approach quickly highlighted clinically important predictors such as
hypertension, hypercholesterolemia, and poor general health while also
revealing potentially modifiable lifestyle factors.

However, I interpreted these findings as descriptive associations rather
than causal relationships because confounding may influence observed
differences.


## Self-reported Health Measures
### Interview Insight

I intentionally grouped General Health, Physical Health, and Mental
Health into one analytical domain because they collectively describe a
participant's perceived health status.

Rather than interpreting each variable independently, I viewed them as
complementary indicators of overall disease burden and quality of life.

## Social Determinants of Health (SDOH)
### Interview Insight

When performing descriptive analysis, I grouped variables into clinical
domains rather than analyzing them individually.

This domain-based approach improves interpretability, mirrors the way
healthcare professionals think about patient risk, and creates a more
coherent narrative throughout the analysis.
## Age as a Risk Factor
### Interview Insight

Although age was originally encoded numerically (1–13), I transformed it
into clinically meaningful age groups for descriptive reporting.

For predictive modeling, the original ordinal coding is retained to
preserve information and avoid unnecessary feature engineering that
might reduce model performance.

## Notebook 04A
### Interview Insight

Before selecting a statistical test, I first considered the measurement
scale and underlying assumptions of the variable rather than applying the
same test to every comparison.

This approach helps ensure that statistical conclusions are both valid
and interpretable.

### Interview Insight

Although formal normality tests are commonly taught, I did not rely on
them for this dataset because the sample size exceeds 250,000
observations.

Instead, I considered graphical inspection, descriptive statistics, and
the Central Limit Theorem when selecting the appropriate statistical
test.

### Interview Insight

When working with large healthcare datasets, I do not rely solely on
p-values because very large sample sizes can make even trivial
differences statistically significant.

I therefore report effect sizes alongside hypothesis tests to better
evaluate the practical importance of observed differences.

## Cohen's d Interpretation

### Interview Insight

For this analysis, I reported both the Welch t-test and Cohen's d.

Because the BRFSS dataset contains more than 250,000 respondents,
statistical significance alone provides limited information.

By reporting effect size alongside the hypothesis test, I demonstrated
that the BMI difference was not only statistically significant but also
clinically meaningful.

### Chi-square Test for Binary Variables
### Interview Insight

For categorical variables, I used the Chi-square test to evaluate
whether two variables were statistically associated.

Because statistical significance alone does not describe the strength of
the association, I also reported Cramer's V as an effect size measure.

## Function
### Interview Insight

I separated statistical significance from practical significance.

Rather than ranking variables by p-values, I ranked them by Cramer's V,
which better reflects the strength of association in a large healthcare
dataset.

This approach improves interpretation and avoids overemphasizing results
driven primarily by the very large sample size.

## Why did you report both p-values and Cramer's V?

With over 250,000 observations, almost any difference becomes statistically significant.

To avoid overstating findings, I reported Cramer's V alongside p-values to evaluate practical significance.

This allows stakeholders to distinguish variables that are merely statistically significant from those with clinically meaningful associations.

## Notebook 04A Summary

## Statistical Testing Summary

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

## Notebook 5
## Why use stratified train-test split?

The prevalence of diabetes is approximately 14%, meaning the dataset is moderately imbalanced.

Using stratified sampling preserves the outcome distribution in both the training and testing datasets.

Without stratification, one subset could contain substantially more diabetic patients than the other, producing unstable model estimates and biased evaluation metrics.

## Why check the mean and standard deviation after scaling?

Feature scaling should always be verified rather than assumed.

Means close to zero and standard deviations close to one confirm that the StandardScaler has been correctly fitted and applied.

This simple quality-control step helps detect preprocessing mistakes before model training.

## Why use Logistic Regression as the first model?

Logistic Regression is simple, interpretable, and widely accepted in healthcare research.

It provides an excellent baseline model and allows direct interpretation through odds ratios.

More complex models should demonstrate meaningful improvement over this transparent benchmark before being considered for deployment.

## Why generate probabilities instead of only predicted labels?

Binary predictions only indicate the predicted class.

Predicted probabilities provide estimated risk and allow flexible decision thresholds depending on clinical priorities.

For example, in diabetes screening, a lower probability threshold may be selected to improve sensitivity and identify more high-risk patients.

## Why save the trained model?

Training machine learning models can be computationally expensive.

Saving the fitted model allows reproducible predictions, consistent evaluation, and deployment without retraining.

Model persistence is standard practice in production machine learning workflows.

## Notebook 6
## Why compare Random Forest with Logistic Regression?

Logistic Regression provides transparency and interpretable coefficients,
whereas Random Forest can capture nonlinear effects and complex interactions.

I used the same features and test split for both models so that the comparison
would reflect differences in algorithm performance rather than differences in
data preparation.

A more complex model should only be preferred if it provides a meaningful
improvement in clinically relevant metrics.

## How did you choose between Logistic Regression and Random Forest?

I compared both models using the same predictors and identical testing data.

I did not select the model based solely on accuracy. Because the project concerns
diabetes risk screening, I placed greater emphasis on recall, F1-score, ROC-AUC,
and the false-negative count.

I also considered interpretability. Logistic Regression provides transparent
odds ratios, while Random Forest may offer stronger predictive performance but
is more difficult to explain.

## Notebook 8

## Why Random Forest Feature Importance?

Tree-based models are often criticized as "black boxes."

Feature importance provides a straightforward way to explain
which variables contributed most to model predictions.

Although feature importance does not establish causality,
it improves transparency
and facilitates communication with clinicians
and public health stakeholders.

## Notebook 9

## Why compare two machine learning models?

No single model is universally best.

Logistic Regression provides transparency and easy interpretation through model coefficients.

Random Forest captures nonlinear relationships and interactions that Logistic Regression cannot.

Comparing both models allows stakeholders to balance predictive performance with explainability depending on the intended application.
