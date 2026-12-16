# Pandas Intermediate — Assessment and Revision

## Day 8 checkpoint

- Theory and guided business case: complete.
- Final assessment: 8.67/10 (86.7%); passing threshold: 80%.
- Assessment passed; targeted revision pending.

## Assessment results

| Topic | Score / 1 |
|---|---:|
| Multiple-column sorting | 1 |
| Calculated columns | 1 |
| GroupBy | 1 |
| Named aggregations | 1 |
| Left join cardinality | 0.67 |
| Outer join | 1 |
| Duplicate removal | 1 |
| Standard ranking | 1 |
| Grouped dense ranking | 0 |
| Practical data cleaning and aggregation | 1 |

## Revision 1 — Left join cardinality

```python
result = customers.merge(orders, on="customer_id", how="left")
```

Count output records, not unique customers. Each left row contributes one row per matching right row, or one unmatched row with missing right-side values.

| Customer | Matching orders | Output rows |
|---|---:|---:|
| A | 2 | 2 |
| B | 1 | 1 |
| C | 0 | 1 |
| D | 0 | 1 |
| Total | 3 | 5 |

A missing value is not a missing row.

## Revision 2 — Grouped dense ranking

```python
df["profit_rank"] = df.groupby("category")["profit"].rank(
    method="dense", ascending=False
)
```

Rank distinct values within each category, highest first; map ranks back to original row order. Ties share ranks without gaps.

| Category | Profit | Rank |
|---|---:|---:|
| Electronics | 15000 | 1 |
| Electronics | 8000 | 2 |
| Electronics | 8000 | 2 |
| Furniture | 3000 | 3 |
| Furniture | 6000 | 2 |
| Furniture | 9000 | 1 |

SQL equivalent: `DENSE_RANK() OVER (PARTITION BY category ORDER BY profit DESC)`.

## Engineering reminders

- Read the requested metric and output column before coding.
- Profit margin is profit / revenue * 100, not revenue / cost.
- Avoid redundant column overwrites; round the final calculation.
- Named aggregation pattern: `alias=("source_column", "function")`.
- `keep=False` removes all occurrences of repeated keys; this was answered correctly in the final assessment.
- Aggregate cleaned data, not the original duplicated dataset.

## Business case takeaway

Electronics generated 29,000 profit on 100,000 revenue (29% margin). Furniture generated 9,000 profit on 23,000 revenue (39.13% margin). Electronics leads in absolute profit; Furniture leads in margin. Category margin is total profit divided by total revenue, not the unweighted average of product margins.

## Revision backlog

- [ ] Predict left join output row counts independently.
- [ ] Write grouped dense ranking code and predict ranks independently.
- [ ] Close Day 8 targeted revision after successful retest.
- [ ] Revisit pending Day 6 NumPy broadcasting and Day 7 Pandas foundations assessments separately.

Next lecture: Day 9 — Exploratory Data Analysis (EDA). Keep revision short and spaced across subsequent sessions.
