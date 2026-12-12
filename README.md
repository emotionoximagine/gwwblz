> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# Market Tracker

A daily automated tracker for a small set of assets I follow: Malaysian equities, the ringgit, US equities, gold and Bitcoin. A GitHub Actions job runs every morning, fetches the latest daily closes, saves them to [`data/prices.csv`](data/prices.csv), and rebuilds the chart and statistics below.

_Last updated: 2026-12-25 02:37 UTC_

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="charts/performance-dark.png">
  <img alt="Line chart of each asset's price over the last 12 months, rebased to 100" src="charts/performance-light.png">
</picture>

| Asset | Last close | Date | 1D | 1M | 1Y | 30D vol (ann.) | Max drawdown (1Y) |
|---|---:|---|---:|---:|---:|---:|---:|
| FBM KLCI | 1,547.52 | 2026-12-24 | +0.70% | -0.91% | -7.79% | 11.0% | -14.77% |
| USD/MYR | 4.16 | 2026-12-25 | -0.29% | +1.03% | +2.30% | 4.9% | -5.11% |
| S&P 500 (SPY) | 740.23 | 2026-12-24 | +0.79% | +2.98% | +8.06% | 20.9% | -11.91% |
| Gold | 3,646.70 | 2026-12-24 | +0.78% | +2.38% | -19.01% | 22.8% | -33.90% |
| Bitcoin | 49,539.44 | 2026-12-25 | +5.18% | -17.95% | -43.21% | 90.7% | -55.62% |

## How the numbers are calculated

- **1D / 1M / 1Y**: the change from the last close on or before 1 day, 30 days and 365 days ago.
- **30D vol (ann.)**: the standard deviation of daily log returns over the past 30 days, annualised using the number of trading days the asset had over the past year (about 252 for stocks, 365 for Bitcoin).
- **Max drawdown (1Y)**: the largest decline from a running peak over the past 12 months.
- **USD/MYR** is ringgit per US dollar, so an increase means the ringgit has weakened.

## How it works

| File | Purpose |
|---|---|
| `tickers.csv` | Assets to track (Yahoo Finance symbols). Add or remove rows here. |
| `tracker.py` | Fetches data, merges it into the CSV, calculates stats, draws charts, and writes this README. |
| `README.template.md` | The template this README is generated from. Edit this file, not `README.md`. |
| `.github/workflows/daily.yml` | Runs the tracker every day at 22:17 UTC and commits any changes. |

On the first run, it backfills 12 months of history. After that, each run pulls the last 10 days, and newer values overwrite older ones, so a partial bar is corrected the next day. Bitcoin trades every day, so there is new data on weekends as well.

Run it locally:

```bash
pip install -r requirements.txt
python tracker.py
```

Data comes from Yahoo Finance through the unofficial [yfinance](https://github.com/ranaroussi/yfinance) library and is for personal, educational use. Not financial advice.

---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
