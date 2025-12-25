# 📈 Regression Analysis: Red Wine Quality & Boston Housing

This project performs a comprehensive Regression Analysis on two distinct datasets: **Red Wine Quality** and **Boston Housing**. The analysis explores relationships between variables, fits multiple linear regression models, and evaluates model performance using statistical metrics and diagnostic plots.

## 📂 Project Overview

The project is divided into two main parts, each addressing a specific regression problem:

### Part 1: Red Wine Quality Analysis
* **Objective**: To model the chemical properties of wine and understand their influence on target variables like `pH` and `alcohol`.
* **Key Tasks**:
    * **Multiple Linear Regression**: Predicting `pH` using all other physicochemical properties.
    * **Significance Testing**: Identifying statistically significant predictors based on p-values.
    * **Diagnostics**: Checking for non-linearity and outliers using Residuals vs. Fitted plots and Q-Q plots.
    * **Interaction Effects**: Exploring how interactions between variables (e.g., `density * pH`) affect alcohol content.

### Part 2: Boston Housing Analysis
* **Objective**: To predict the per capita crime rate (`CRIM`) based on various socio-economic and housing factors in Boston.
* **Key Tasks**:
    * **Simple Linear Regression**: Fitting individual models for each predictor to find statistically significant associations.
    * **Multiple Linear Regression**: Building a combined model with all predictors to explain variance in the crime rate.
    * **Comparative Analysis**: Comparing the significance of predictors (like `NOX`, `RM`, `DIS`) in simple vs. multiple regression settings to identify multicollinearity.

## 📊 Datasets

### 1. Red Wine Quality (`winequality-red.csv`)
Contains physicochemical tests for red variants of the Portuguese "Vinho Verde" wine.
* **Features**: `fixed acidity`, `volatile acidity`, `citric acid`, `residual sugar`, `chlorides`, `free sulfur dioxide`, `total sulfur dioxide`, `density`, `sulphates`, `alcohol`, `quality`.
* **Target**: `pH` (for Part 1a), `alcohol` (for Part 1c).

### 2. Boston Housing (`boston.csv`)
Contains housing data collected by the U.S. Census Service for the Boston area.
* **Target**: `CRIM` (per capita crime rate by town).
* **Features**:
    * `ZN`: Proportion of residential land zoned for lots over 25,000 sq.ft.
    * `INDUS`: Proportion of non-retail business acres per town.
    * `CHAS`: Charles River dummy variable.
    * `NOX`: Nitric oxides concentration.
    * `RM`: Average number of rooms per dwelling.
    * `AGE`: Proportion of owner-occupied units built prior to 1940.
    * `DIS`: Weighted distances to five Boston employment centres.
    * `RAD`: Index of accessibility to radial highways.
    * `TAX`: Full-value property-tax rate per $10,000.
    * `PTRATIO`: Pupil-teacher ratio by town.
    * `B`: 1000(Bk - 0.63)^2 where Bk is the proportion of blacks by town.
    * `LSTAT`: % lower status of the population.
    * `MEDV`: Median value of owner-occupied homes in $1000's.

## 🛠️ Technologies & Libraries Used

The analysis is implemented in Python using a Jupyter Notebook. Key libraries include:

* **Pandas**: For data loading and manipulation.
* **Statsmodels**: The core library used for OLS (Ordinary Least Squares) regression, summary statistics (`model.summary()`), and formula-based modeling (`smf.ols`).
* **Matplotlib & Seaborn**: For generating diagnostic plots (residual plots, correlation heatmaps).
* **NumPy**: For numerical operations.

## 🧠 Key Findings

* **Wine Analysis**:
    * Predictors like `fixed acidity`, `residual sugar`, `chlorides`, and `sulphates` were found to be statistically significant for predicting `pH`.
    * Diagnostic plots revealed some non-linearity in the data.
    * Interaction models (e.g., `density * pH`) provided significant insights into determining alcohol levels.

* **Boston Housing**:
    * In simple regression, most variables (e.g., `RAD`, `TAX`, `LSTAT`) showed a significant relationship with Crime Rate (`CRIM`).
    * In the multiple regression model, `R-squared` was approximately **0.44**, indicating the model explains ~44% of the variance in crime rates.
    * Discrepancies between simple and multiple regression results highlighted the presence of **multicollinearity** among predictors (e.g., `NOX` and `DIS`).

## 🚀 How to Run

1.  Clone this repository.
2.  Ensure you have the required libraries installed:
    ```bash
    pip install pandas statsmodels matplotlib seaborn numpy
    ```
3.  Open the Jupyter Notebook:
    ```bash
    jupyter notebook "Regression Analysis.ipynb"
    ```
4.  Run the cells sequentially to reproduce the models and plots.

> **Note**: Ensure the dataset files `boston.csv` and `winequality-red.csv` are in the same directory as the notebook.
