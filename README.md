# Red Wine Quality Prediction Using Machine Learning

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Regression-orange)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Modeling-f7931e?logo=scikitlearn)
![Status](https://img.shields.io/badge/Project-Academic-green)

## Project Overview

This project explores the application of Machine Learning regression algorithms to predict red wine quality based on physicochemical properties.

The study uses the Red Wine Quality dataset from the UCI Machine Learning Repository. Several regression algorithms are implemented and compared to identify the model with the best predictive performance.

This project is developed as part of the **Final Project of the Machine Learning Course at IPB University**.

## Research Objectives

The main objectives of this project are:

1. To develop Machine Learning regression models for predicting red wine quality based on physicochemical characteristics.
2. To compare the predictive performance of different regression algorithms.
3. To identify physicochemical features that are most associated with wine quality predictions.
4. To evaluate model performance using appropriate regression metrics.

## Dataset Description

The dataset used in this project is the **Red Wine Quality Dataset**, obtained from the UCI Machine Learning Repository.

Dataset characteristics:

| Attribute | Description |
|---|---|
| Dataset | Red Wine Quality |
| Source | UCI Machine Learning Repository |
| Initial Samples | 1,599 |
| Samples After Removing Duplicates | 1,359 |
| Input Features | 11 physicochemical properties |
| Target Variable | Quality |
| Problem Type | Regression |

### Input Features

The dataset contains 11 physicochemical attributes:

- Fixed Acidity
- Volatile Acidity
- Citric Acid
- Residual Sugar
- Chlorides
- Free Sulfur Dioxide
- Total Sulfur Dioxide
- Density
- pH
- Sulphates
- Alcohol

The target variable is `quality`, representing the sensory quality score of red wine.

## Methodology

The project follows these main stages:

### 1. Data Understanding and Exploratory Data Analysis (EDA)

- Dataset inspection and statistical analysis.
- Duplicate and missing value identification.
- Feature distribution analysis.
- Correlation analysis between physicochemical properties and wine quality.
- Data visualization using appropriate plots.

### 2. Data Preprocessing

- Removal of duplicate records.
- Train-test splitting using an 80:20 ratio.
- Feature standardization using StandardScaler.
- Log transformation where appropriate.
- Pipeline-based preprocessing to prevent data leakage.

### 3. Model Development

Four regression models are evaluated:

| Model | Description |
|---|---|
| Dummy Regressor | Baseline model using the mean prediction |
| Linear Regression | Linear relationship modeling |
| Support Vector Regression (SVR) | Nonlinear regression using RBF kernel |
| Multi-Layer Perceptron (MLP) | Neural network-based regression |

### 4. Hyperparameter Tuning

GridSearchCV is used to optimize model hyperparameters.

The optimization process uses:

- 5-fold cross-validation.
- 3 repetitions of cross-validation.
- RMSE as the primary model selection metric.

### 5. Model Evaluation

Model performance is evaluated using three regression metrics:

- **MAE (Mean Absolute Error):** Measures the average absolute prediction error.
- **RMSE (Root Mean Squared Error):** Measures prediction error while penalizing larger errors.
- **R-squared (R²):** Measures the proportion of target variance explained by the model.

## Model Evaluation Results

The following table presents the final evaluation results on the test dataset.

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Dummy Regressor | 0.692 | 0.819 | 0.000 |
| Linear Regression | 0.507 | 0.652 | 0.367 |
| SVR (RBF) | 0.506 | 0.652 | 0.366 |
| MLP Regressor | 0.519 | 0.683 | 0.305 |

### Best Model

SVR achieved the lowest cross-validation RMSE of **0.648**, making it the selected model based on cross-validation performance.

However, the final test evaluation showed that SVR and Linear Regression achieved nearly identical RMSE values of 0.652.

This indicates that the performance advantage of SVR over Linear Regression is relatively small on the test dataset.

## Feature Analysis

Feature importance analysis was conducted using permutation importance and Linear Regression coefficients.

The most notable features associated with wine quality predictions include:

| Feature | Association with Predicted Quality |
|---|---|
| Alcohol | Positive |
| Sulphates | Positive |
| Volatile Acidity | Negative |
| Total Sulfur Dioxide | Negative |

These findings indicate that physicochemical properties provide useful information for predicting wine quality.

However, feature associations do not necessarily imply causal relationships.

## Key Findings

The main findings of this project are:

1. SVR achieved the best cross-validation performance among the evaluated models.
2. SVR and Linear Regression demonstrated nearly identical performance on the test dataset.
3. Machine Learning models outperformed the Dummy Regressor baseline.
4. Alcohol, sulphates, volatile acidity, and total sulfur dioxide were among the most notable features associated with quality predictions.
5. The imbalanced distribution of quality scores remains a challenge, particularly when predicting extreme quality values.

## Limitations and Future Improvements

Several limitations were identified:

- The dataset contains an imbalanced distribution of wine quality scores.
- Wine quality is based on sensory evaluations, which may involve subjective judgments.
- The model has limited predictive performance for extreme quality scores.
- Only physicochemical properties are considered as input features.

Future improvements may include:

- Evaluating additional regression algorithms.
- Exploring alternative feature engineering techniques.
- Applying methods to address imbalanced target distributions.
- Testing the models on the White Wine Quality dataset.

## Repository Structure

```text
kelompok2-paralel2-machine-learning/
│
├── README.md
├── .gitignore
│
├── data/
│   └── winequality-red.csv
│
├── notebooks/
│   └── wine_quality_prediction.ipynb
│
├── reports/
│   ├── project_report.pdf
│   └── presentation.pdf
│
├── figures/
│
├── results/
│
├── requirements.txt
│
└── LICENSE
```

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Contributors

**Group 2 – Parallel 2**

| No. | Name | NIM |
|:---:|---|:---:|
| 1 | Dennise Patricia Ibrahim | M0405241003 |
| 2 | Carlos Jeffrin Joshua Worabai | M0405241027 |
| 3 | Rifqa Nasywa Kamila | M0405241028 |
| 4 | Shabrina Ramadhani Kireina Jasmine | M0405241035 |
| 5 | Widya Aulianti | M0405241083 |

**Institution:** IPB University  
**Course:** Machine Learning  
**Academic Year:** 2026/2027

## References

1. Cortez, P., Cerdeira, A., Almeida, F., Matos, T., & Reis, J. (2009). Modeling wine preferences by data mining from physicochemical properties. Decision Support Systems, 47(4), 547–553.
2. UCI Machine Learning Repository. Wine Quality Dataset.

Dataset: https://archive.ics.uci.edu/dataset/186/wine+quality

---

*This project was developed for academic purposes as part of the Machine Learning course at IPB University.*
