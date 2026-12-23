# Unemployment Analysis with Python

An exploratory data analysis of unemployment in India, focused on the impact of **COVID-19**.

## Dataset

"Unemployment in India" (Kaggle): monthly records by region and Rural/Urban area, May 2019 to June 2020. After removing 28 empty rows it has 740 records from 28 regions.

## Tech Stack

Python, pandas, matplotlib, seaborn, Jupyter Notebook

## Workflow

1. Load the dataset
2. Data inspection and cleaning (shape, data types, null values, type conversion)
3. Exploratory Data Analysis (region-wise averages, month-wise trend)
4. Visualisations (time series, top 10 bar chart, correlation heatmap)
5. Pre-COVID vs. COVID comparison

## Results

| Mean rate | Pre-COVID | COVID |
|---|---|---|
| Unemployment | 9.51% | 17.77% |
| Employment | 39.58% | 32.41% |
| Labour participation | 43.89% | 39.33% |

## Key Insights

- The monthly average peaked at about 24.9% in May 2020.
- Tripura and Haryana have the highest average unemployment.
- Puducherry, Tamil Nadu and Jharkhand saw the largest increases during COVID-19.

## Screenshots

![Monthly Trend](screenshots/01_monthly_trend.png)

![Major States](screenshots/02_major_states.png)

![Top10 States](screenshots/03_top10_states.png)

![Correlation Heatmap](screenshots/04_correlation_heatmap.png)

![Covid Comparison](screenshots/05_covid_comparison.png)

## How to Run

```bash
pip install pandas matplotlib seaborn notebook
jupyter notebook HossamBadawy_Task2.ipynb
```

## Author

Hossam Badawy
