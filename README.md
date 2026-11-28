# Data Types and Data Wrangling on Fuel Data

A pandas data wrangling exercise on the **FERC Form 1 fuel dataset**, which holds
29,523 records of the fuel that US power plants burned between 1994 and 2018:
the fuel type, the quantity, its heat content and its cost.

## What I did

- **Explored the data:** summary statistics for every column with
  `describe(include='all')`
- **Handled missing values:** found the gaps with `isnull().sum()` and filled
  the missing `fuel_unit` values with the most common unit, `mcf`
- **Grouped and counted:** records per fuel unit, per report year, and the first
  record for each fuel type
- **Combined DataFrames:** split the data in two, then rebuilt it with inner,
  outer and left merges and with `concat`, and checked the results with
  `assert`
- **Checked for duplicate rows**

## Skills practised

Data types in pandas, missing value imputation, `groupby`, merging and joining
DataFrames, and data validation.

## Running the notebook

Open it in [Google Colab](https://colab.research.google.com/) or run it locally
with Jupyter:

```bash
git clone https://github.com/Qwamzz/Data-Types-and-Data-Wrangling-on-fuel-data.git
cd Data-Types-and-Data-Wrangling-on-fuel-data
pip install pandas jupyter
jupyter notebook
```

Place `fuel_ferc1.csv` next to the notebook before running it.

Related: [Data Visualization and Representation on Fuel Data](https://github.com/Qwamzz/Data-Visualization-and-Representaion-on-fuel-data)
