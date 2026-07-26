# Home Price Prediction — Simple Linear Regression

Predicts home prices based on area (sq ft) using simple linear regression.

## Overview
- Built a linear regression model (`y = mx + b`) to predict home prices from area.
- Trained on a small dataset of home prices in Monroe Township, NJ.
- Predicted prices for homes of 3300 sq ft and 5000 sq ft.

## Tech Stack
- Python
- Pandas
- Matplotlib
- Scikit-learn (`sklearn.linear_model.LinearRegression`)

## Steps
1. Loaded home price data (`homeprices.csv`) into a Pandas DataFrame.
2. Visualized area vs. price using a scatter plot.
3. Trained a `LinearRegression` model on area (X) and price (y).
4. Extracted model coefficient (slope) and intercept.
5. Predicted prices for new area values and exported results to `predictions.csv`.

## Files
- `linear_regression_home_prices.ipynb` — main notebook with code and plots
- `homeprices.csv` — training data
- `predictions.csv` — sample output predictions

## How to Run
```bash
pip install pandas scikit-learn matplotlib
jupyter notebook linear_regression_home_prices.ipynb
```

## Result
Model successfully predicts home prices with a linear fit, visualized via a best-fit line over the scatter plot of actual data points.
