# BigMart Sales Prediction

Predict sales for BigMart outlets using CatBoost, XGBoost, and Random Forest.

## Data
- `train_v9rqX0R.csv` – training data
- `test_AbJTz2l.csv` – test data

## Features
- Item properties: Weight, MRP, Fat Content
- Outlet properties: Size, Type, Location

## Models
- CatBoost with Optuna hyperparameter tuning
- XGBoost
- Random Forest

## Outputs
- Submission CSV: `outputs/BigMart_CatBoost_Optuna.csv`

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/BigMart_modeling.ipynb