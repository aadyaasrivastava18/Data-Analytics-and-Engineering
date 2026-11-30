# Day 07 --- Pandas Foundations

**Status:** Lecture complete; practical revision and assessment pending
(pass threshold: 80%).

## 1. Data structures

Pandas supports structured data manipulation, cleaning and analysis. A
Series is one-dimensional; a DataFrame is two-dimensional.

``` python
import pandas as pd

df = pd.DataFrame({
    "customer": ["Asha", "Riya", "Neha", "Kabir", "Rahul"],
    "revenue": [1000, 2000, 3000, 4000, 5000]
})
df["revenue"]    # Series: shape (5,)
df[["revenue"]]  # DataFrame: shape (5, 1)
```

## 2. Dataset inspection

  Operation      Purpose
  -------------- --------------------------------------
  `df.shape`     (rows, columns)
  `df.ndim`      Number of dimensions
  `df.head(2)`   First two rows
  `df.tail(2)`   Last two rows
  `df.columns`   Column labels
  `df.dtypes`    Column data types
  `df.info()`    Structure, non-null counts and types

`head()` and `tail()` accept counts, not positions. Default count: 5.

## 3. Indexing and slicing

  Method   Selection                      Slice stop
  -------- ------------------------------ ------------------------
  `iloc`   Zero-based integer positions   Exclusive
  `loc`    Index and column labels        Inclusive when present

``` python
df.iloc[2, 1]          # 3000
df.iloc[1:3, 1:2]      # Revenue: 2000, 3000; shape (2, 1)
df.iloc[:, 0:1]        # All rows, customer column as DataFrame
df.loc[1:3, "revenue"] # 2000, 3000, 4000; Series

df.index = ["C101", "C102", "C103", "C104", "C105"]
df.loc["C103", "revenue"]  # 3000
df.iloc[2, 1]             # 3000
```

Index labels need not match integer positions. Select rows first, then
columns. A slice preserves the selected axis; a scalar selector can
reduce dimensionality.

## 4. Boolean filtering

Equivalent to SQL WHERE. A comparison produces a Boolean mask;
`df[mask]` selects matching rows.

``` python
df[df["revenue"] >= 3000]
df[(df["revenue"] >= 2000) & (df["revenue"] < 5000)]
df[(df["revenue"] < 2000) | (df["revenue"] >= 4000)]
df[~(df["revenue"] < 4000)]
```

-   `&`: AND; `|`: OR; `~`: NOT (Boolean inversion).
-   Parenthesize each comparison when combining conditions.
-   `>` and `<` exclude equality; `>=` and `<=` include equality.
-   Use `==` for equality, not assignment `=`.
-   Use `df["revenue"]`, not an undefined bare column name.

## 5. Missing values

Missing values may be represented by `NaN`, `None` or `pd.NA`. Zero is a
valid value.

``` python
df["revenue"].isna()       # Boolean mask
df["revenue"].isna().sum() # Missing count
df.isna().sum()            # Missing count per column
df.dropna(subset=["revenue"]) # Remove rows with missing revenue
df["revenue"].fillna(0)       # Return filled Series; no saved change
```

`dropna()` preserves original index labels by default. Choose a
replacement based on business meaning; unknown revenue is not
necessarily zero.

## 6. Persisting transformations

``` python
df["revenue"] = df["revenue"].fillna(0)
df = df.dropna(subset=["revenue"])
```

By default these methods return transformed objects; assignment saves
the result in the variable or column.

## 7. Applied analytics workflow

``` python
df = pd.DataFrame({
    "customer": ["Asha", "Riya", "Neha", "Kabir", "Rahul"],
    "revenue": [1000, None, 3000, None, 5000]
})
missing_before = df["revenue"].isna().sum()  # 2
# Assume missing revenue means zero for this exercise.
df["revenue"] = df["revenue"].fillna(0)
missing_after = df["revenue"].isna().sum()   # 0
high_revenue = df[df["revenue"] >= 3000]    # Neha, Rahul
```

## Revision checkpoint

-   Practice positional slicing and label slicing independently.
-   Translate business requirements into exact comparison operators.
-   Write multi-condition filters without syntax hints.
-   Distinguish returned values from saved DataFrame changes.
-   Complete practical retest and Day 7 assessment before marking
    complete.
