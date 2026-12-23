# Car Price Prediction

A machine learning project that predicts the **selling price** of a used car.

## Dataset

"Vehicle dataset from cardekho" (Kaggle), file `Car details v3.csv`: 8,128 records, 6,926 after removing duplicates.

## Tech Stack

Python, pandas, NumPy, scikit-learn, matplotlib, seaborn, Jupyter Notebook

## Workflow

1. Load the dataset
2. Data cleaning (duplicates, categorical values, units, null values)
3. Feature engineering (car age, brand)
4. Exploratory Data Analysis
5. One-Hot Encoding and correlation heatmap
6. Train/test split (80/20)
7. Train Linear Regression, Random Forest and Gradient Boosting
8. Evaluate with MAE, RMSE, R2 and 5-fold cross-validation
9. Feature importance

## Results

| Model | CV R2 | Test MAE | Test RMSE | Test R2 |
|---|---|---|---|---|
| Linear Regression | 0.718 | 137,905 | 270,692 | 0.666 |
| Random Forest | 0.886 | 72,796 | 128,445 | 0.925 |
| Gradient Boosting | 0.887 | 82,775 | 130,789 | 0.922 |

**Best model: Random Forest.**

## Key Insights

- Max power and car age are the most important features.
- Prices fall as cars get older.
- Diesel cars have the highest median price.

## Screenshots

![Chart 1](screenshots/01.png)

![Chart 2](screenshots/02.png)

![Chart 3](screenshots/03.png)

![Chart 4](screenshots/04.png)

![Chart 5](screenshots/05.png)

![Chart 6](screenshots/06.png)

![Chart 7](screenshots/07.png)

## How to Run

```bash
pip install numpy pandas scikit-learn matplotlib seaborn notebook
jupyter notebook HossamBadawy_Task3.ipynb
```

## Author

Hossam Badawy
