# Iris Flower Classification

A machine learning project that predicts the species of an iris flower (**Setosa**, **Versicolor** or **Virginica**) from its physical measurements.

## Dataset

The built-in Iris dataset from `sklearn.datasets.load_iris()`: 150 samples, 4 numerical features (sepal length and width, petal length and width), 3 balanced classes and no missing values.

## Tech Stack

Python, pandas, NumPy, scikit-learn, matplotlib, seaborn, Jupyter Notebook

## Workflow

1. Load the dataset
2. Exploratory Data Analysis (shape, data types, null values, descriptive statistics)
3. Visualisations (class distribution, pairplot, box plots)
4. Stratified 80/20 train/test split
5. Feature selection discussion (ANOVA F-scores)
6. Train Logistic Regression and K-Nearest Neighbors
7. Evaluate with accuracy, confusion matrix, classification report and 5-fold cross-validation

## Results

| Model | Cross-validation accuracy | Test accuracy |
|---|---|---|
| Logistic Regression | 96.7% | 96.67% |
| K-Nearest Neighbors (k=5) | 97.5% | 100% |

**Best model: KNN.** It scored slightly higher on both measures. The difference is very small, so it is not conclusive on a dataset of this size.

## Key Insights

- Petal length and petal width are the most discriminative features.
- Setosa is clearly separated from the other two species.
- Versicolor and Virginica overlap slightly.

## Screenshots

![Chart 1](screenshots/01.png)

![Chart 2](screenshots/02.png)

![Chart 3](screenshots/03.png)

![Chart 4](screenshots/04.png)

## How to Run

```bash
pip install numpy pandas scikit-learn matplotlib seaborn notebook
jupyter notebook HossamBadawy_Task1.ipynb
```

## Author

Hossam Badawy
