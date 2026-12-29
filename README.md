# Supervised House Price Regression

A supervised machine learning project that predicts residential property sale prices from historical housing features using regression modeling.

## Overview
Pricing residential properties accurately is difficult because values depend on many interacting factors—such as living area, basement size, build quality, neighborhood, and year of construction. This project builds an end-to-end regression pipeline to estimate sale prices and identify the key drivers behind property valuation.

## Project Workflow
1. **Exploratory Data Analysis (EDA):** Dataset overview, missing value inspection, target (`SalePrice`) distribution, and feature correlations.
2. **Data Preprocessing:** Handling missing values, outlier treatment, data type fixes, and quality checks.
3. **Feature Engineering:** Log transformation of `SalePrice`, categorical encoding, feature selection, and scaling.
4. **Model Development:** Train-test split, baseline and tuned regression models, and hyperparameter optimization.
5. **Evaluation & Insights:** Model comparison using regression metrics, feature importance analysis, and practical valuation takeaways.

## Dataset
Uses historical housing data containing structural, location, and condition attributes (e.g., `LotArea`, `GrLivArea`, `TotalBsmtSF`, `OverallQual`, `YearBuilt`, `Neighborhood`, and target variable `SalePrice`).  
*See the CSV file in the repository for the full list of columns.*

## Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
- **Environment:** Jupyter Notebook

## Repository Structure
```text
supervised-house-price-regression/
├── proper_price_data.csv                # Historical housing dataset (.csv)
├── mini_project_suppervised_learning.ipynb          # Analysis & regression modeling (.ipynb)
├── .gitignore
└── README.md