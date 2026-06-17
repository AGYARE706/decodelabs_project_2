# Product Sales Region Analysis

A structured data analysis project for regional product sales. The notebook explores sales patterns across regions, products, and stores, then builds a model to predict order revenue (`TotalPrice`).

## Project Files

| File | Description |
|------|-------------|
| `Product-Sales-Region.xlsx` | Source dataset (1,500 orders, 19 columns) |
| `product_sales_analysis.ipynb` | Main analysis notebook |

## Dataset Overview

The dataset includes order-level records with fields such as:

- **Geography:** Region, StoreLocation, RegionManager
- **Product:** Product, Quantity, UnitPrice, Discount
- **Customer:** CustomerType, CustomerName, PaymentMethod
- **Order details:** OrderDate, DeliveryDate, TotalPrice, ShippingCost, Promotion, Returned

## Notebook Sections

1. **Data Collection and Understanding** — load data, inspect schema, and check quality
2. **Data Cleaning and Preprocessing** — handle missing values, engineer features, prepare for analysis
3. **Exploratory Data Analysis (EDA)** — distributions, correlations, and sales trends
4. **Data Visualisation** — charts for regions, products, promotions, and seasonality
5. **Predictive Model** — Linear Regression and Random Forest to forecast `TotalPrice`

## Requirements

- Python 3.10+
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- openpyxl
- jupyter (to run the notebook)

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter
```

## How to Run

1. Clone or download this project.
2. Place `Product-Sales-Region.xlsx` in the project root (same folder as the notebook).
3. Open and run the notebook:

```bash
jupyter notebook product_sales_analysis.ipynb
```

Or open `product_sales_analysis.ipynb` in VS Code / Cursor and run all cells.

## Model Summary

The notebook compares two regression models on a hold-out test set:

| Model | Purpose |
|-------|---------|
| Linear Regression | Baseline model |
| Random Forest | Best-performing model (higher R², lower error) |

Target variable: **TotalPrice** (total order revenue).

## Notes

- Missing promotion values are treated as `"No Promotion"`.
- `OrderID` and `CustomerName` are excluded from the model to avoid overfitting.
- Run all notebook cells in order for correct results.
