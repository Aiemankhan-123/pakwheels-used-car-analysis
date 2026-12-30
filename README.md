# Pakistan Automobile Market: Used Car Price Analysis

### Exploratory, SQL-Based and Inferential Statistical Analysis

## 1. Project Overview

This project explores the used automobile market in Pakistan using the **Pakistan Automobile Market: PakWheels Dataset 2024**, obtained from Kaggle.

The project combines SQL analysis, data cleaning, exploratory data analysis (EDA), and inferential statistical techniques to investigate automobile listings and understand the factors associated with used car prices.

The project covers both cars and motorcycles in its broader SQL analysis, while the detailed statistical analysis focuses specifically on used cars.

## 2. Project Objectives

- Explore the Pakistan automobile market using automobile listing data.
- Clean and prepare raw automobile data for analysis.
- Perform SQL queries to investigate market trends and vehicle characteristics.
- Examine the distribution of used car prices.
- Investigate relationships between prices and vehicle characteristics.
- Compare advertised prices across transmission types, fuel types, and cities.
- Apply statistical hypothesis testing.
- Develop a multiple regression model to examine factors associated with used car prices.

## 3. Tools and Technologies

| Category | Tools |
|---|---|
| Programming | Python |
| Database and Queries | SQL |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Statistical Analysis | SciPy, Statsmodels |
| Development Environment | Jupyter Notebook |
| Report Preparation | LaTeX, Overleaf |

## 4. Project Workflow

### 4.1 Data Cleaning and Preparation

- Inspected and cleaned automobile listing data.
- Handled missing and invalid values.
- Prepared separate datasets for cars and motorcycles.
- Processed important variables, including price, mileage, manufacturing year, and engine capacity.
- Identified potentially suspicious mileage observations.

### 4.2 SQL Analysis

SQL queries were used to explore the automobile market, including:

- Vehicle listings and their characteristics.
- Price-related patterns.
- Transmission and fuel-type distributions.
- Automobile brands and categories.
- Comparisons between cars and motorcycles.

### 4.3 Exploratory Data Analysis

Python was used to explore the cleaned datasets through descriptive statistics and visualizations.

The analysis included:

- Price distributions.
- Comparisons of prices by transmission and fuel type.
- Correlation analysis.
- Identification of potential price outliers.

### 4.4 Inferential Statistical Analysis

The statistical analysis focused on 588 used car listings.

Methods included:

- Descriptive statistics.
- Spearman rank correlation.
- Mann–Whitney U test.
- Kruskal–Wallis test.
- Multiple linear regression using log-transformed prices.
- Regression diagnostics, including VIF, Breusch–Pagan, and Shapiro–Wilk tests.

## 5. Key Statistical Findings

- Used car prices exhibited a positively skewed distribution.
- Vehicle age and mileage showed negative associations with advertised prices.
- Engine capacity showed a positive association with advertised prices.
- Automatic cars had higher median advertised prices than manual cars.
- Overall price differences were statistically significant across fuel types and the selected cities.
- The regression model explained approximately 84% of the variation in log-transformed advertised prices within the sample.

## 6. Dataset Information

**Dataset:** Pakistan Automobile Market: PakWheels Dataset 2024

**Author:** Azhar Saleem

**Source:** [Kaggle Dataset](https://www.kaggle.com/datasets/azharsaleem/pakistan-automobile-market-pakwheels-dataset)

The project includes three dataset files:

- `all_listings.csv` — Combined automobile listings.
- `cars_clean.csv` — Cleaned car listings.
- `bikes_clean.csv` — Cleaned motorcycle listings.

The detailed statistical analysis uses a final sample of 588 used car listings.

**Note:** Prices represent advertised listing prices, not confirmed transaction prices.

## 7. Project Structure

```text
pakwheels-used-car-analysis/
│
├── data/
│   ├── all_listings.csv
│   ├── cars_clean.csv
│   └── bikes_clean.csv
│
├── notebooks/
│   ├── data_cleaning.ipynb
│   ├── EDA.ipynb
│   ├── SQL_Analysis.ipynb
│   └── Statistical_Analysis.ipynb
│
├── reports/
│   └── Statistical_Analysis.pdf
│
├── images/
│   ├── price_distribution_histograms.png
│   ├── transmission_price_boxplot.png
│   ├── fuel_type_price_boxplot.png
│   ├── spearman_correlation_heatmap.png
│   └── used_car_price_outliers.png
│
└── README.md
```

## 8. Limitations

- The dataset contains advertised prices rather than confirmed selling prices.
- The available listings may not represent the entire used automobile market in Pakistan.
- Inspection scores have substantial missing observations.
- Some fuel categories have relatively small sample sizes.
- Factors such as vehicle condition, accident history, maintenance, and ownership history are not fully captured.

## 9. Author

**Aieman Khan**

BS Statistics | Aspiring Data Analyst

Data Analytics Portfolio Project