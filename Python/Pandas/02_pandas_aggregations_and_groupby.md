# Pandas — Aggregations and GroupBy

> Day 8 · Python for Data Analytics and Engineering · Part 1

## 1. Example dataset

```python
import pandas as pd

df = pd.DataFrame({
    "product": ["Laptop", "Chair", "Phone", "Table", "Monitor"],
    "category": ["Electronics", "Furniture", "Electronics", "Furniture", "Electronics"],
    "revenue": [50000, 8000, 30000, 15000, 20000],
    "cost": [35000, 5000, 22000, 9000, 14000]
})
```

## 2. Sorting records

```python
# Ascending and descending
df_sorted = df.sort_values(by="revenue", ascending=False)
```

```python
# Category ascending, revenue descending within each category
df.sort_values(by=["category", "revenue"], ascending=[True, False])
```

SQL equivalent: `ORDER BY category ASC, revenue DESC`.
Sorting returns a new DataFrame by default and preserves original index labels.

## 3. Calculated columns and filtering

```python
df["profit"] = df["revenue"] - df["cost"]
df["profit_margin"] = (df["profit"] / df["revenue"] * 100).round(2)

# Filter rows without overwriting the metric
high_margin = df[df["profit_margin"] > 30]
```

Vectorized operations calculate values across entire columns without explicit loops. The filter returns Chair and Table. In production, handle zero revenue before division and avoid rounding before threshold comparisons when precision matters.

## 4. Basic aggregations

| KPI | Pandas | SQL |
|---|---|---|
| Total | `.sum()` | `SUM(column)` |
| Average | `.mean()` | `AVG(column)` |
| Minimum | `.min()` | `MIN(column)` |
| Maximum | `.max()` | `MAX(column)` |
| Non-null count | `.count()` | `COUNT(column)` |
| Distinct non-null count | `.nunique()` | `COUNT(DISTINCT column)` |
| Row count | `len(df)` | `COUNT(*)` |

```python
df["revenue"].sum()  # 123000
df["profit"].mean()  # 7600.0
```

## 5. GroupBy

Group records by a business dimension, select a metric, and apply an aggregation.

```python
df.groupby("category")["revenue"].sum()
df.groupby("category")["profit"].mean()
df.groupby("category")["profit"].min()
```

```sql
SELECT category, SUM(revenue) AS total_revenue
FROM sales
GROUP BY category;
```

| category | Total revenue | Average profit | Minimum profit |
|---|---:|---:|---:|
| Electronics | 100000 | 9666.67 | 6000 |
| Furniture | 23000 | 4500.00 | 3000 |

## 6. Multiple aggregations on one metric

```python
df.groupby("category")["profit"].agg(["sum", "mean", "min"])
```

| category | sum | mean | min |
|---|---:|---:|---:|
| Electronics | 29000 | 9666.67 | 6000 |
| Furniture | 9000 | 4500.00 | 3000 |

## 7. Aggregating multiple columns

```python
df.groupby("category").agg({
    "revenue": "mean",
    "profit": "max"
})
```

A dictionary maps each input column to its aggregation method. The resulting column names remain `revenue` and `profit` in this example.

## 8. Named aggregations — leadership KPI summary

```python
category_kpis = df.groupby("category").agg(
    total_revenue=("revenue", "sum"),
    total_profit=("profit", "sum"),
    average_profit=("profit", "mean"),
    product_count=("product", "count")
)
```

Pattern: `output_column=("input_column", "aggregation_method")`.

| category | total_revenue | total_profit | average_profit | product_count |
|---|---:|---:|---:|---:|
| Electronics | 100000 | 29000 | 9666.67 | 3 |
| Furniture | 23000 | 9000 | 4500.00 | 2 |

```sql
SELECT category,
       SUM(revenue) AS total_revenue,
       SUM(profit) AS total_profit,
       AVG(profit) AS average_profit,
       COUNT(product) AS product_count
FROM sales
GROUP BY category;
```

Named aggregations make KPI definitions explicit and dashboard outputs easier to interpret. `product_count` counts non-null product records, not necessarily distinct products. The grouping key is the index by default; index management is covered in the next lesson.

## 9. Common errors and engineering checks

| Error | Correction |
|---|---|
| Incorrect column name or capitalization | Match `df.columns` exactly |
| Wrong metric in `groupby()` | Identify dimension, metric and aggregation separately |
| Using `.aggregation()` literally | Use `.sum()`, `.mean()`, etc. |
| Missing commas in named aggregations | Separate keyword arguments with commas |
| Comparing numerical values with strings | Use `30`, not `"30"` |
| Assigning a filter to the metric column | Use `df[condition]` to select rows |
| Incorrect comparison boundary | `>` excludes equality; `>=` includes it |
| Confusing count with unique count | Use `.count()` or `.nunique()` as required |

## Learning checkpoint

- Lecture: sorting, calculated columns, aggregations and GroupBy covered.
- Revision focus: business metric selection, filtering versus assignment, and syntax accuracy.
- Day 8 final assessment: pending.
- Next: `03_pandas_data_transformation.md` — index management, joins, duplicates and ranking.
