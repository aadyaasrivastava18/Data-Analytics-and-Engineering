# Pandas — Data Transformation

**Day 8 | Status:** Concepts covered; ranking revision, business case study and final assessment pending.

```python
import pandas as pd
```

## 1. Index management

By default, `groupby()` uses grouping keys as the result index. Keep them as regular columns for dashboard exports and subsequent joins.

```python
summary = df.groupby("category")["revenue"].sum().reset_index()
# Equivalent here:
summary = df.groupby("category", as_index=False)["revenue"].sum()
```

`reset_index(drop=True)` discards the old index instead of converting it into a column.

## 2. Combining datasets — merge

```python
customers = pd.DataFrame({"customer_id": [101, 102, 103],
                          "name": ["Asha", "Riya", "Neha"]})
orders = pd.DataFrame({"customer_id": [101, 101, 104],
                       "amount": [5000, 2000, 3000]})

result = pd.merge(customers, orders, on="customer_id", how="left")
```

| `how` | SQL equivalent | Retained keys | Example rows |
|---|---|---|---:|
| `inner` | INNER JOIN | Matching keys only | 2 |
| `left` | LEFT JOIN | All left keys | 4 |
| `right` | RIGHT JOIN | All right keys | 3 |
| `outer` | FULL OUTER JOIN | Keys from both sides | 5 |

Outer join output:

| customer_id | name | amount |
|---|---|---:|
| 101 | Asha | 5000 |
| 101 | Asha | 2000 |
| 102 | Riya | NaN |
| 103 | Neha | NaN |
| 104 | NaN | 3000 |

### Join cardinality

- Count records, not distinct keys. A key with `m` matching left rows and `n` matching right rows produces `m * n` rows.
- Unmatched rows are retained according to the join type; missing values appear in the other side's columns.
- A join does not automatically deduplicate records.
- Engineering safeguard: `validate="one_to_many"` checks the expected relationship in this customer-to-orders example.
- Unlike typical SQL equality joins, Pandas can match null keys to each other. Check missing keys before merging.

## 3. Duplicate detection and removal

```python
df.duplicated()                         # Boolean Series; all columns
df.duplicated().sum()                   # Count repeated rows after first occurrence
df.duplicated(subset=["order_id"])      # Compare business keys
df_cleaned = df.drop_duplicates()       # SQL SELECT DISTINCT * equivalent
```

Example:

| Index | order_id | amount |
|---:|---|---:|
| 0 | O101 | 1000 |
| 1 | O102 | 2000 |
| 2 | O101 | 1500 |
| 3 | O103 | 3000 |
| 4 | O102 | 2500 |

```python
df_cleaned = df.drop_duplicates(subset=["order_id"], keep="last")
total_revenue = df_cleaned["amount"].sum()
```

| keep | Rule | Retained indexes | Total |
|---|---|---|---:|
| `"first"` | First occurrence (default) | 0, 1, 3 | 6000 |
| `"last"` | Last occurrence | 2, 3, 4 | 7000 |
| `False` | Only keys appearing exactly once | 3 | 3000 |

- `drop_duplicates()` preserves original indexes unless `ignore_index=True` is used.
- Sort by a reliable update timestamp before keeping the latest record; last row does not necessarily mean latest update.
- Choose the business key carefully: multiple orders from the same customer are not necessarily duplicates.
- Save the returned DataFrame; select the numeric metric before summing.

## 4. Ranking

```python
df["revenue_rank"] = df["revenue"].rank(method="min", ascending=False)
df["dense_rank"] = df["revenue"].rank(method="dense", ascending=False)
df["row_number"] = df["revenue"].rank(method="first", ascending=False)
```

| Revenue | min / RANK | dense / DENSE_RANK | first / ROW_NUMBER |
|---:|---:|---:|---:|
| 9000 | 1 | 1 | 1 |
| 8000 | 2 | 2 | 2 |
| 8000 | 2 | 2 | 3 |
| 6000 | 4 | 3 | 4 |
| 6000 | 4 | 3 | 5 |
| 2000 | 6 | 4 | 6 |

- `ascending=False`: highest value gets rank 1.
- `min`: ties share the lowest occupied rank; subsequent ranks can have gaps.
- `dense`: ties share a rank; no gaps.
- `first`: ties are broken by existing row order. SQL ROW_NUMBER equivalence assumes non-null values and equivalent tie-breaking.
- Ranking does not sort the DataFrame. Missing values are unranked by default; ranks are typically floats.

### Ranking within categories (SQL PARTITION BY)

```python
df["category_rank"] = (
    df.groupby("category")["revenue"]
      .rank(method="dense", ascending=False)
)
```

```sql
DENSE_RANK() OVER (PARTITION BY category ORDER BY revenue DESC)
```

| Product | Category | Revenue | Category rank |
|---|---|---:|---:|
| A | Electronics | 2000 | 2 |
| B | Electronics | 5000 | 1 |
| C | Electronics | 5000 | 1 |
| D | Furniture | 8000 | 1 |
| E | Furniture | 3000 | 3 |
| F | Furniture | 6000 | 2 |

Rank each category independently, assign equal ranks to ties, then return ranks in original row order.

## Revision checkpoint

- [x] Index management practice
- [x] Join syntax and join types covered
- [x] Duplicate detection and removal covered
- [x] Ranking methods covered
- [ ] Revise join row counts and grouped ranking
- [ ] Business analytics case study
- [ ] Final assessment (target: at least 80%)

The lecture concepts are covered, but mastery is not yet verified.
