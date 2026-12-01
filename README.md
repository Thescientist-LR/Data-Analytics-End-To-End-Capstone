# End-to-End Retail Analytics — Power BI capstone

A full analytics pass over three years of retail transactions: cleaning, RFM customer segmentation, cohort retention, and product-level profitability — modelled and visualised in Power BI.

**About the data:** this is a practice dataset (50,000 orders, 1,000 customers, 36 months — clearly synthetic). The value here is the method and the model, not a business finding. Every number below is recomputed from the CSVs in this repo, not from the dashboard.

## Headline numbers

| Metric | Value |
|---|---|
| Period | Jan 2022 – Dec 2024 (36 months) |
| Orders | 50,000 |
| Revenue | 64,860,361.28 |
| Profit | 27,573,717.26 |
| Gross margin | 42.5% |
| Average order value | 1,297.21 |
| Strongest month | Jul 2024 — 2,008,893 |
| Weakest month | Feb 2023 — 1,626,961 |

Revenue is remarkably flat month to month — a range of about ±12% across three years — which is itself the finding: there is no seasonal story in this dataset, so segmentation is where the useful signal lives.

## Customer segmentation (RFM, 1,000 customers)

| Segment | Customers |
|---|---|
| Loyal | 206 |
| At Risk | 181 |
| Champions | 162 |
| New Customers | 147 |
| Lost | 122 |
| Potential Loyalist | 119 |
| Others | 63 |

Two numbers matter here:

- **6,188,035 of historic revenue sits in the "Lost" segment** — customers who have bought and then stopped.
- **181 customers are "At Risk"** — the segment where a retention campaign earns its money first, because they are still reachable.

## Product performance (9 category / sub-category rows)

| Category / Sub-category | Revenue | Margin |
|---|---|---|
| Furniture / Tables | 9,034,691 | 45.2% |
| Office Supplies / Paper | 8,228,462 | 39.3% |
| Technology / Phones | 7,521,838 | 44.5% |
| Furniture / Chairs | 6,305,994 | 35.9% |

Tables are the strongest line; **Chairs carry the highest revenue of the weakest group with the thinnest margin** — the obvious candidate for a pricing or discount review.

## Cohort retention

Five monthly cohorts, tracked from month 0 to month 12. An average cohort starts with 200 active customers and is at 147 by month 12.

## What is in this repo

- `Capstone Project.pbix` — the Power BI model and dashboards (needs Power BI Desktop; GitHub cannot preview it, which is why the screenshots are below)
- `executive_summary.csv` — monthly orders, revenue, profit, margin, average order value
- `product_analysis.csv` — category-level revenue, profit, margin, discount
- `customer_rfm_segmented.csv` — per-customer recency, frequency, monetary, RFM scores and segment
- `cohort_data.csv` — active customers by cohort and months since first order

## Dashboards

![Executive overview](Executive%20Overview.png)
![Customer intelligence](Customer%20Intelligence.png)
![Product deep dive](Product%20Deep%20Drive.png)
![Heat map 1](Heat%20Map%201.png)
![Heat map 2](Heat%20Map%202.png)

## Reproducing the numbers

The four CSVs are the exported query outputs behind the dashboards. Recomputing the headline table with pandas:

```python
import pandas as pd
ex = pd.read_csv("executive_summary.csv")
print(ex.orders.sum(), ex.revenue.sum(), ex.profit.sum())
print(ex.profit.sum() / ex.revenue.sum())          # 0.425
pr = pd.read_csv("product_analysis.csv").sort_values("revenue", ascending=False)
rf = pd.read_csv("customer_rfm_segmented.csv")
print(rf.groupby("Segment").size())
print(rf.loc[rf.Segment == "Lost", "monetary"].sum())   # 6,188,035
```

## What I would do next

1. Reconcile the dashboard totals against the CSV exports — they should agree to the naira, and any drift means a filter is hiding rows.
2. Replace "Lost" with a time-based churn definition (e.g. no order in 180 days) so the segment is measurable month to month.
3. Test whether Chair margin improves by capping the discount rate rather than cutting price.
