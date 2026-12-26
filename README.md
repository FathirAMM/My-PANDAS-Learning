# My pandas learning

A beginner-friendly notebook on **pandas**, the Python library for working with tables of data.

Open [`PANDAS-PythonDataAnalysisLibrary.ipynb`](PANDAS-PythonDataAnalysisLibrary.ipynb). Every cell has a short comment saying what it does.

## What it covers

1. DataFrames and Series: the two main pandas objects
2. Reading and writing CSV files
3. Exploring data with `info()`, `describe()`, `head()` and `tail()`
4. Selecting columns and rows with `[]`, `loc` and `iloc`
5. Filtering rows with conditions, `&`, `|` and `isin()`
6. Sorting with `sort_values()` and `nlargest()`
7. Grouping with `groupby()`, `agg()` and `value_counts()`
8. Finding and filling missing values
9. Text columns with the `.str` methods
10. Adding new columns
11. Six practice questions with answers, plus a bonus

## Data

- `Salaries.csv`: San Francisco city employee pay, 2011–2014 (148,654 rows), from the public SF Salaries dataset on Kaggle.
- `cows_and_goats.csv`: a tiny file the notebook writes to show `to_csv()`.

## Run it

```bash
pip install pandas jupyter
jupyter notebook PANDAS-PythonDataAnalysisLibrary.ipynb
```

Or upload the notebook and `Salaries.csv` to Google Colab.
