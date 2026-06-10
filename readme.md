# Customer Churn Prediction

This folder contains a machine learning project for predicting whether a customer is likely to churn (leave a bank/service). The main work is documented in the Jupyter notebook under `notebooks/EDA.ipynb`, and the dataset used for analysis is `customer_data.csv`.

## Project Overview

The goal of this project is to:
- explore customer behavior and churn patterns,
- identify useful features for prediction,
- compare a few machine learning models,
- build a reusable churn prediction pipeline.

## Folder Structure

- `customer_data.csv` — raw customer dataset used for training and analysis.
- `notebooks/EDA.ipynb` — exploratory data analysis, visualization, feature engineering, and model evaluation.
- `requirements.txt` — Python dependencies required to run the project.

## Dataset Summary

The dataset contains 10,000 records and 12 columns, including:
- `customer_id`
- `credit_score`
- `country`
- `gender`
- `age`
- `tenure`
- `balance`
- `products_number`
- `credit_card`
- `active_member`
- `estimated_salary`
- `churn` (target variable: `0 = no churn`, `1 = churn`)

## Setup

1. Create and activate a Python environment.
2. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

3. Open the notebook in VS Code or Jupyter:

   ```bash
   jupyter notebook notebooks/EDA.ipynb
   ```

## What You’ll Find in the Notebook

The notebook includes:
- data loading and inspection,
- missing value checks,
- descriptive statistics,
- visual exploration of churn patterns,
- feature engineering ideas,
- model comparison and evaluation,
- saving the best model pipeline.

## Recommended Next Steps

If you want to extend this project further, you can:
- try more models such as XGBoost or LightGBM,
- tune hyperparameters,
- add model explainability,
- deploy the final model as an API or web app.

## Notes

This README is based only on the contents of this project folder and focuses on the current churn-prediction workflow available here.
