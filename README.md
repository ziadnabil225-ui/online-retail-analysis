# Online Retail Sales Analysis

Exploratory data analysis of one year of transactions from a UK online gift retailer, in a single Jupyter notebook.

**Dataset:** [Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail) from the UCI Machine Learning Repository (541,909 rows, 01/12/2010 - 09/12/2011). This repo includes a random sample of **30,006 rows** in `data/online_retail_sample.csv` so the notebook runs in seconds. Download the full file from UCI to run it on everything.

## What the notebook does

1. **Load and inspect** the data: shape, dtypes, describe, head, tail.
2. **Quality checks**: missing values, duplicated rows, cancelled invoices, negative quantities, and an Isolation Forest on `Quantity` and `UnitPrice` to flag unusual transactions.
3. **Cleaning**, with the number of rows removed at each step: missing customer IDs, cancellations, non-positive quantities or prices, duplicates, then the Isolation Forest outliers (30,006 rows in, 21,706 rows out).
4. **Four KPIs** with `groupby` / `agg` / `sort_values`, plus revenue by country and the top 10 products.
5. **Three charts**: monthly revenue (trend over time), top 10 products by revenue, revenue by day of week.

## The 4 KPIs (on the cleaned sample)

| KPI | Value |
| --- | --- |
| Total revenue | £385,668.18 |
| Orders | 10,040 |
| Customers | 3,372 |
| Average order value | £38.41 |

## What the charts show

- **Monthly revenue** builds through the year and peaks in November (£56,410), the run-up to Christmas. December is low only because the data stops on 9 December.
- **Top products**: REGENCY CAKESTAND 3 TIER, WHITE HANGING HEART T-LIGHT HOLDER and JUMBO BAG RED RETROSPOT bring in the most revenue.
- **Day of week**: Thursday is the strongest day, Saturday has no sales at all.

## How to run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
jupyter notebook online_retail_analysis.ipynb
```

Then run all cells. The notebook is saved with its outputs, so the charts and tables are visible on GitHub without running anything.

## Files

- `online_retail_analysis.ipynb` - the notebook, executed
- `data/online_retail_sample.csv` - 30,006-row sample of the UCI dataset
