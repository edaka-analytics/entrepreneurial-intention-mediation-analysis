Entrepreneurial Education and Entrepreneurial Intention
A Parallel Mediation Analysis Using Python
Project Overview

This research project examines the effect of Entrepreneurial Education (EE) on Entrepreneurial Intention (EI) and investigates the mediating roles of:

Attitude (ATT)

Perceived Behavioral Control (PBC)

The study applies parallel mediation analysis implemented entirely in Python, demonstrating reproducible statistical modelling within a data science environment.

This work reflects a rigorous quantitative research framework integrating psychometric validation, regression modelling, and bootstrapped mediation testing.

Research Objectives

To determine whether entrepreneurial education significantly predicts entrepreneurial intention.

To assess the direct and indirect effects of entrepreneurial education on entrepreneurial intention.

To examine whether attitude and perceived behavioral control mediate this relationship.

To implement mediation modelling using Python-based statistical tools.

Dataset Description

Sample Size: 370 respondents

Design: Cross-sectional survey

Measurement: Likert-scale instrument

Constructs Measured
Construct	Items	Description
Entrepreneurial Education (EE)	7	Exposure to entrepreneurship training
Entrepreneurial Intention (EI)	7	Intention to start a business
Attitude (ATT)	5	Evaluation of entrepreneurship as desirable
Perceived Behavioral Control (PBC)	4	Confidence in entrepreneurial ability

Composite scores were constructed after validation.

Psychometric Validation
Exploratory Factor Analysis (EFA)

Principal Component Analysis

Varimax rotation

Factor loading threshold ≥ 0.60

KMO values > 0.70

Poorly loading items removed

Reliability Analysis (Cronbach’s Alpha)
Construct	α
Entrepreneurial Education	0.81
Entrepreneurial Intention	0.82
Attitude	0.81
Perceived Behavioral Control	0.79

All constructs demonstrated acceptable internal consistency (α ≥ 0.70).

Data Preparation in Python

The Python workflow included:

SPSS data import

Missing value diagnostics and cleaning

Composite score construction

Descriptive statistical analysis

Correlation matrix computation

Regression diagnostics

Bootstrapped mediation modelling

Regression assumptions verified:

Linearity

Normality of residuals

Homoscedasticity

Independence of errors

No multicollinearity

Descriptive Statistics (Python Output)

All variables reported mean values above 4.0, indicating strong agreement with entrepreneurship-related statements.

Variable	Mean	Std. Dev
Entrepreneurial Education	4.1	0.60
Entrepreneurial Intention	4.3	0.69
Attitude	4.0	0.73
Perceived Behavioral Control	4.3	0.70

Skewness and kurtosis values indicated approximate normality.

Correlation Analysis (Python Results)

Pearson correlation analysis showed statistically significant positive relationships:

EE → EI: r = 0.346, p < 0.01

PBC → EI: r = 0.478, p < 0.01

ATT → EI: r = 0.307, p < 0.01

No correlation exceeded 0.80, indicating absence of multicollinearity.

Regression Analysis (Python Implementation)
Simple Linear Regression

Entrepreneurial Education significantly predicted Entrepreneurial Intention:

R² = 0.120

F(1, 368) ≈ 50

p < 0.001

Entrepreneurial education explained 12% of the variance in entrepreneurial intention.

Parallel Mediation Analysis (Bootstrapped in Python)

Bootstrapping (5000 resamples) was used to estimate indirect effects and confidence intervals.

Total Effect (c path)

EE → EI
β = 0.398
p < 0.001

Direct Effect (c′ path)

EE → EI (controlling for mediators)
β = 0.261
p < 0.001

Total Indirect Effect

β = 0.137
95% CI [0.061, 0.223]
Significant mediation effect

Specific Indirect Effects

Through Perceived Behavioral Control

β = 0.122
95% CI [0.056, 0.202]
Statistically significant mediator

Through Attitude

β = 0.015
95% CI [-0.020, 0.054]
Not statistically significant

Interpretation of Findings

Entrepreneurial education directly increases entrepreneurial intention.

Perceived behavioral control significantly mediates this relationship.

Attitude does not significantly mediate the relationship.

The mediation model explains approximately 28% of variance in entrepreneurial intention.

These findings support cognitive-based models of entrepreneurial behavior and reinforce the importance of confidence-building mechanisms in entrepreneurship education.

Technologies Used

Python

pandas

numpy

matplotlib

seaborn

scikit-learn

pyreadstat

Jupyter Notebook

All analyses were conducted in a fully reproducible computational environment.

Author

Daka Enoch
Quantitative Researcher | Statistical Modelling | Data Science
Entrepreneurship & Behavioral Research Analytics
