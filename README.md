# Food Delivery Time Prediction (Linear Regression)

Predicts how long a food delivery will take (`delivery_time_min`) from order and trip details, using linear regression in Python.

## Dataset
`mamata_linear_regression.xlsx` has 2,000 orders and 7 columns:

| Column | Description |
|---|---|
| `order_id` | Unique order ID (not used for modelling) |
| `distance_km` | Delivery distance |
| `items_in_order` | Number of items |
| `traffic_level` | Low / Medium / High |
| `prep_time_min` | Food preparation time |
| `weather` | Clear / Rainy |
| `delivery_time_min` | **Target**: total delivery time |

## Workflow
1. **Data cleaning**: removed 30 duplicate rows, fixed messy labels (`LOW`, `low`, ` Low` → `Low`), turned impossible values (negative or absurdly large items/prep time) into missing values, and filled missing values.
2. **Visualization**: distributions, scatter plots, boxplots by traffic/weather, correlation heatmap.
3. **Data splitting**: 80% train / 20% test.
4. **Model selection**: compared Linear Regression, Ridge and Lasso with 5-fold cross-validation.
5. **Model building**: trained Linear Regression on the training set.
6. **Model evaluation**: R², MAE and RMSE on the test set, plus actual-vs-predicted and residual plots.

## Results (test set)
| Metric | Value |
|---|---|
| R² | ~0.95 |
| MAE | ~2.8 min |
| RMSE | ~4.0 min |

Train and test scores are close, so the model is not overfitting. Distance is the strongest factor, followed by traffic level, prep time and weather.

## Tech Stack
Python, pandas, NumPy, matplotlib, seaborn, scikit-learn

## How to Run
1. Open `Delivery_Time_Simple.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Run all cells and upload `mamata_linear_regression.xlsx` when prompted.

## Possible Improvements
- Add interaction features (e.g. distance × traffic)
- Compare with non-linear models like Random Forest or Gradient Boosting
