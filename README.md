# Vendor Performance Analysis

A data analytics project to identify opportunities for improving vendor relationships, reducing inventory losses, and maximizing profitability.

---

## What This Project Does

Analyzes vendor and sales data to answer 5 real business questions:

1. Which brands need promotions or price changes?
2. Which vendors drive the most sales and profit?
3. Does buying in bulk actually save money?
4. Which vendors have too much unsold inventory?
5. Do top vendors and low vendors have different profit margins?

---

## Project Structure

```
├── data/                              → Raw CSV files
├── logs/                              → Log files
├── ingestion_db.py                    → Loads CSV files into database
├── get_vendor_summary.py              → Builds the master summary table
├── Exploratory_Data_Analysis.ipynb    → Data exploration & visualizations
├── Vendor_Performance_Analysis.ipynb  → Business insights & statistics
├── vendor_performance.pbix            → Power BI dashboard
├── vendor_sales_summary.csv           → Final output dataset
└── Vendor_Performance_Report.pdf      → Summary report
```

---

## How It Works

```
Raw CSVs  →  ingestion_db.py  →  SQLite DB  →  get_vendor_summary.py  →  Analysis & Dashboard
```

**Step 1 — ingestion_db.py**
Reads all CSV files from the `data/` folder and loads them into a local SQLite database automatically.

**Step 2 — get_vendor_summary.py**
Runs a SQL query joining 4 tables, cleans the data, and adds 4 new KPI columns:

| Column | Formula |
|---|---|
| Gross Profit | Sales − Purchase Cost |
| Profit Margin | (Gross Profit / Sales) × 100 |
| Stock Turnover | Units Sold / Units Purchased |
| Sales to Purchase Ratio | Sales $ / Purchase $ |

---

## Key Results

### 198 brands can grow with simple promotions
These brands have high margins (>65%) but very low sales. A small price drop or promotion could unlock significant revenue.

### Top 10 vendors = 65% of all purchases
Too much dependency on a handful of suppliers. If one fails, the whole supply chain is at risk.

### Buying in bulk cuts costs by 72%

| Order Size | Cost Per Unit |
|---|---|
| Small | $39.06 |
| Medium | $15.49 |
| Large | $10.78 |

### $2.71M is sitting in unsold inventory
The worst offenders:

| Vendor | Unsold Stock Value |
|---|---|
| Diageo North America Inc | $722K |
| Jim Beam Brands Company | $555K |
| Pernod Ricard USA | $471K |

### Low-performing vendors actually have higher margins (41.55% vs 31.17%)
They just aren't reaching enough customers — a distribution and marketing problem, not a product problem.

---

## Tech Stack

| What | Tool |
|---|---|
| Language | Python 3 |
| Data Processing | Pandas |
| Database | SQLite, SQLAlchemy |
| Visualization | Matplotlib, Seaborn |
| Statistics | SciPy |
| Dashboard | Power BI |
| Notebooks | Jupyter |

---

## How to Run

```bash
# Install dependencies
pip install pandas sqlalchemy matplotlib seaborn scipy jupyter

# Create logs folder
mkdir -p logs

# Load data into database
python ingestion_db.py

# Build the vendor summary
python get_vendor_summary.py

# Open notebooks
jupyter notebook Exploratory_Data_Analysis.ipynb
jupyter notebook Vendor_Performance_Analysis.ipynb
```

---

## Recommendations

| # | Action |
|---|---|
| 1 | Run promotions on 198 high-margin, low-sales brands |
| 2 | Add more vendors to reduce supply chain risk |
| 3 | Negotiate bulk deals to cut unit costs |
| 4 | Clear out $2.71M in slow-moving inventory |
| 5 | Help low-performing vendors with marketing & distribution |

---

## Resources

**Libraries**
- [Pandas](https://pandas.pydata.org/docs/) — Data processing
- [SQLAlchemy](https://docs.sqlalchemy.org/en/20/) — Database connection
- [Matplotlib](https://matplotlib.org/stable/contents.html) — Visualization
- [Seaborn](https://seaborn.pydata.org/) — Statistical plots
- [SciPy](https://docs.scipy.org/doc/scipy/reference/stats.html) — Hypothesis testing
- [Power BI](https://learn.microsoft.com/en-us/power-bi/) — Dashboard

**Concepts**
- [Inventory Turnover — Investopedia](https://www.investopedia.com/terms/i/inventoryturnover.asp)
- [Profit Margin — Investopedia](https://www.investopedia.com/terms/g/gross_profit_margin.asp)
- [SQL CTEs — Mode Analytics](https://mode.com/sql-tutorial/sql-cte/)
- [Hypothesis Testing in Python — Towards Data Science](https://towardsdatascience.com/hypothesis-testing-in-machine-learning-using-python-a0dc89e169ce)

---

## Author

**Neha Kumari**
📧 nehanishad200311@gmail.com
🔗 [LinkedIn](https://linkedin.com/in/neha-kumari200311)
🐙 [GitHub](https://github.com/reminder1111)
