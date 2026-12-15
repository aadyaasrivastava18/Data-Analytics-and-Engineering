# Pandas — Sales Performance Case Study

**Day 8 | Status: Practice and final assessment pending**

## Business objective

Help leadership evaluate category profitability and identify top-performing products using revenue, cost, and product-level rankings.

## 1. Input dataset

```python
import pandas as pd

df = pd.DataFrame({
    "product": ["Laptop", "Phone", "Monitor", "Chair", "Table"],
    "category": ["Electronics", "Electronics", "Electronics", "Furniture", "Furniture"],
    "revenue": [50000, 30000, 20000, 8000, 15000],
    "cost": [35000, 22000, 14000, 5000, 9000]
})
```

## 2. Practice tasks

Attempt these before reviewing the reference solution.

1. Calculate product profit and profit margin (%).
2. Generate category-level total revenue, total profit, product count and profit margin.
3. Dense-rank products by revenue within each category.
4. Identify the top revenue product in each category and recommend a business action.

## 3. Reference solution (review after attempting)

### KPI engineering

```python
df["profit"] = df["revenue"] - df["cost"]
df["profit_margin"] = (df["profit"] / df["revenue"].where(df["revenue"] != 0)) * 100
```

Zero revenue produces a missing margin rather than an infinite value.

### Category-level aggregation

```python
summary = df.groupby("category", as_index=False).agg(
    total_revenue=("revenue", "sum"),
    total_profit=("profit", "sum"),
    product_count=("product", "nunique")
)
summary["profit_margin"] = (
    summary["total_profit"] / summary["total_revenue"].where(summary["total_revenue"] != 0) * 100
).round(2)
```

| Category | Total revenue | Total profit | Product count | Margin (%) |
|---|---:|---:|---:|---:|
| Electronics | 100000 | 29000 | 3 | 29.00 |
| Furniture | 23000 | 9000 | 2 | 39.13 |

Category margin is total profit divided by total revenue, not the simple average of individual product margins.

### Grouped ranking

```python
df["category_rank"] = df.groupby("category")["revenue"].rank(
    method="dense", ascending=False
)
top_products = df[df["category_rank"] == 1]
```

| Product | Category | Revenue | Rank |
|---|---|---:|---:|
| Laptop | Electronics | 50000 | 1 |
| Phone | Electronics | 30000 | 2 |
| Monitor | Electronics | 20000 | 3 |
| Chair | Furniture | 8000 | 2 |
| Table | Furniture | 15000 | 1 |

Dense ranking restarts for each category and preserves ties and original row order.

### Business interpretation

Electronics generates the most absolute profit, while Furniture has a higher profit margin. Investigate demand, inventory, and incremental costs before reallocating resources. Revenue rank alone does not measure profitability.

## 4. Revision checkpoints

- Left join: unmatched left rows remain with missing right-side values. Count rows, not unique IDs.
- `drop_duplicates(subset=["order_id"], keep=False)` removes every occurrence of repeated keys.
- `keep="last"` retains the last row in existing order; sort by timestamp first if the latest record is required.
- Grouped dense ranking: rank distinct values independently in each group; highest value is rank 1 when `ascending=False`.

## 5. Learning checkpoint

- Transformation lecture: covered.
- Grouped ranking targeted retest: passed.
- Join cardinality and duplicate removal (`keep=False`): further revision needed.
- Case study: introduced; independent solution pending.
- Final assessment: pending (passing threshold 80%).

Resume at Task 1: write the two calculated-column expressions independently.
