# Statistical Analysis of the Boston Housing Dataset

## Overview

This project performs exploratory data analysis and statistical examination of the Boston Housing dataset.

The analysis focuses on understanding the dataset structure, identifying variable types, calculating descriptive statistics, visualizing probability distributions, and testing whether selected numerical features follow a normal distribution.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy

## Features

- Loading and inspecting the dataset.
- Identifying numerical and categorical variables.
- Calculating descriptive statistics.
- Checking for missing values.
- Visualizing probability distributions of discrete variables.
- Plotting histograms and Kernel Density Estimation (KDE) curves.
- Examining distribution asymmetry and kurtosis.
- Assessing normality using Q-Q plots and the Shapiro–Wilk test.

## Dataset

The project uses the **Boston Housing dataset**, which contains information about housing characteristics and socioeconomic indicators across Boston-area neighborhoods.

The dataset includes 506 observations and 14 variables, including:

- `CRIM` — per capita crime rate.
- `ZN` — proportion of residential land zoned for large lots.
- `INDUS` — proportion of non-retail business acres.
- `CHAS` — Charles River dummy variable.
- `NOX` — nitric oxide concentration.
- `RM` — average number of rooms per dwelling.
- `AGE` — proportion of owner-occupied units built before 1940.
- `DIS` — weighted distance to employment centers.
- `RAD` — accessibility index to radial highways.
- `TAX` — property tax rate.
- `PTRATIO` — pupil-teacher ratio.
- `BLACK` — historical demographic-derived variable.
- `LSTAT` — percentage of lower-status population.
- `MEDV` — median value of owner-occupied homes.

## Analysis

### 1. Dataset Inspection

The initial analysis examines the first and last rows, dataset dimensions, column names, and data types.

### 2. Variable Classification

Variables are classified according to their statistical nature:

- Quantitative variables — continuous or discrete.
- Categorical variables — binary or ordinal.

### 3. Descriptive Statistics

The following characteristics are calculated for numerical variables:

- Mean
- Median
- Standard deviation
- Minimum and maximum values

For categorical variables, the analysis includes the number of unique values and their frequencies.

### 4. Missing Values

The number of missing observations is checked for each column.

### 5. Probability Distributions

Probability distributions of selected discrete variables are visualized using bar charts.

Histograms and Kernel Density Estimation (KDE) curves are used to examine the distributions of continuous variables.

### 6. Normality Testing

The distributions of `MEDV`, `RM`, `CRIM`, and `DIS` are examined using several approaches:

- Histograms and KDE curves for visual assessment.
- Skewness and kurtosis coefficients.
- Normal Q-Q plots.
- Shapiro–Wilk statistical test.

The significance level for the Shapiro–Wilk test is set to 0.05.

## Results and Observations

The analysis demonstrates differences in the distributions of the selected variables.

- `RM` has a distribution that is approximately symmetric compared with the other examined features.
- `CRIM`, `MEDV`, and `DIS` show noticeable skewness.
- The Q-Q plots and Shapiro–Wilk test provide additional evidence for assessing deviations from normality.
- Descriptive statistics and distribution visualizations help identify differences in scale, variability, and data distribution across features.

## Running the Project

### 1. Clone the repository

```bash
git clone https://github.com/ttsnnn/boston-housing-statistical-analysis.git
cd boston-housing-statistical-analysis
```

### 2. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scipy
```

### 3. Run the notebook

Open the Jupyter Notebook and execute the cells sequentially.

Make sure the `Boston.csv` dataset is placed in the `data/` directory and update the file path in the notebook if necessary.

## Academic Context

This project was completed as a university laboratory assignment.

**Author:** Tetiana Matviichuk

**Topic:** Statistical Analysis and Distribution Testing

**Objective:** To explore statistical properties of a dataset, visualize probability distributions, and assess the normality of selected variables.
