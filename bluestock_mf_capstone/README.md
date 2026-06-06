# Bluestock MF Capstone

A full-stack mutual fund analytics project built during a data analytics internship.

## Project Structure

```
bluestock_mf_capstone/
├── data/
│   ├── raw/           ← original downloaded files + live NAV CSVs
│   ├── processed/     ← cleaned, merged CSVs
│   └── db/            ← bluestock_mf.db (SQLite)
├── notebooks/
│   ├── 01_data_ingestion.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_eda_analysis.ipynb
│   ├── 04_performance_analytics.ipynb
│   └── 05_advanced_analytics.ipynb
├── scripts/
│   ├── data_ingestion.py      ← Day 1: load & inspect all CSVs
│   ├── live_nav_fetch.py      ← Day 1: fetch live NAV from mfapi.in
│   ├── etl_pipeline.py        ← Day 2+: clean & load to SQLite
│   ├── compute_metrics.py     ← Day 3+: performance analytics
│   └── recommender.py         ← Day 5+: fund recommender
├── sql/
│   ├── schema.sql
│   └── queries.sql
├── dashboard/
│   └── bluestock_mf.pbix
├── reports/
│   ├── data_quality_summary.txt
│   ├── Final_Report.pdf
│   └── Presentation.pptx
└── README.md
```

## Quick Start

```bash
# 1. Clone the repo
git clone https://github.com/<your-username>/bluestock_mf_capstone.git
cd bluestock_mf_capstone

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run Day 1 data ingestion
python scripts/data_ingestion.py

# 4. Fetch live NAV data
python scripts/live_nav_fetch.py
```

## Datasets

| # | File | Rows | Description |
|---|------|------|-------------|
| 01 | fund_master.csv | 40 | Scheme metadata — AMC, category, expense ratio |
| 02 | nav_history.csv | 46,000 | Daily NAV for all 40 schemes (2022–2025) |
| 03 | aum_by_fund_house.csv | 90 | Quarterly AUM per AMC |
| 04 | monthly_sip_inflows.csv | 48 | Monthly SIP inflow & account data |
| 05 | category_inflows.csv | 144 | Net inflows by equity category |
| 06 | industry_folio_count.csv | 21 | Total folios by fund type (quarterly) |
| 07 | scheme_performance.csv | 40 | Returns, Sharpe, alpha, beta, drawdown |
| 08 | investor_transactions.csv | 32,778 | Simulated investor buy/sell/SIP data |
| 09 | portfolio_holdings.csv | 322 | Stock-level holdings per scheme |
| 10 | benchmark_indices.csv | 8,050 | Daily closes for NIFTY50, NIFTY100, etc. |

## API Source

Live NAV data is fetched from [mfapi.in](https://api.mfapi.in) — a free, public AMFI NAV API.

## Data Quality Notes

- All 40 AMFI codes in `fund_master` are fully covered in `nav_history`. ✓
- `monthly_sip_inflows.yoy_growth_pct` has 12 nulls (first 12 months — expected, no prior-year data).
- `portfolio_holdings.portfolio_date` is uniformly set to 2025-12-31 (single snapshot date).

## Git Commit History

| Commit | Description |
|--------|-------------|
| Day 1  | Data ingestion complete |
