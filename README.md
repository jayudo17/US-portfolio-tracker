# US Multi-Asset Portfolio Tracker

A comprehensive US multi-asset portfolio tracker built in Microsoft Excel (denominated in USD). Designed to mirror institutional portfolio reporting workflows across **US Large-Cap Equities**, **Short-Term US Treasury ETFs (T-Bills / Cash Equivalents)**, and **Intermediate-Term US Treasury Bond ETFs** over a 12-month tracking period (`November 2025 – November 2026`).

---

## Project Overview

This workbook demonstrates cross-market transferability of portfolio accounting and risk analytics—adapting multi-asset tracking conventions from Nigerian markets (`NGN`) to US capital markets (`USD`). Rather than looking at raw price appreciation in isolation, the model tracks cumulative wealth, running peaks, maximum drawdown, and annualized volatility using clean, dynamic Excel formulas (`XLOOKUP`, `SUMIFS`, `SUMPRODUCT`, `STDEV.S`, and `MIN`).

---

## Workbook Architecture

The Excel workbook (`US_Multi_Asset_Portfolio_Tracker.xlsx`) is structured into four interconnected worksheets:

### 1. `Market Data`
* **Asset Master Table:** Stores ticker symbols, company/fund names, asset classes, and dividend/benchmark yields for 6 US securities (`AAPL`, `MSFT`, `NVDA`, `JPM`, `SGOV`, and `IEF`).
* **Historical Price Series:** Tracks monthly closing prices (in `USD`) from November 30, 2025 to November 30, 2026 across all holdings.

<img width="1891" height="471" alt="Screenshot 2026-12-07 171527" src="https://github.com/user-attachments/assets/640125ac-8006-406b-ac69-f7778412e138" />

### 2. `Holdings Tracker`
* **Position & Valuation Engine:** Dynamically pulls current prices via `XLOOKUP` to calculate position market value, cost basis (`$100,000.00` initial capital), portfolio weights, unrealized gains/losses, and simple returns.
* **Asset Class Roll-Up:** Uses `SUMIFS` to aggregate total market valuation and allocation percentages across asset classes (`Equity`, `T-Bill / Cash-Eq`, and `Bond`).

<img width="1890" height="387" alt="Screenshot 2026-12-07 171652" src="https://github.com/user-attachments/assets/bf467bd0-6c0f-44a1-9d54-4409d02c4628" />

### 3. `Risk and Returns`
* **Monthly Return Matrix:** Computes periodic monthly returns across all 6 holdings and calculates weighted monthly portfolio returns via `SUMPRODUCT`.
* **Wealth & Drawdown Tracking:** Models a Cumulative Wealth Index (`Base = 100`), running peaks, and periodic drawdowns (`=MIN(...)` on the drawdown column to capture peak-to-trough decline).
* **Performance & Risk Summary:** Calculates arithmetic mean monthly return, Compound Annual Growth Rate (CAGR), monthly volatility, and annualized volatility.

<img width="1771" height="362" alt="Screenshot 2026-12-07 171739" src="https://github.com/user-attachments/assets/e39376a6-aae7-440c-8b85-c4606afb1573" />

### 4. `Dashboard`
* **Executive KPI Cards:** Displays headline portfolio figures including Total Portfolio Value, Total Gain/Loss, Annualized Return (CAGR), Annualized Volatility, and Maximum Drawdown.
* **Interactive PivotTable & Charts:** Summarizes market value and unrealized gains/losses grouped by asset class and individual ticker alongside visual charts for portfolio reporting.

<img width="1861" height="563" alt="Screenshot 2026-12-07 171817" src="https://github.com/user-attachments/assets/be15b94a-8486-447d-ab6e-7851b0abc68f" />

---

## Portfolio Snapshot & Key Metrics

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Initial Cost Basis** | `$100,000.00` | Deployed across 6 US equity & Treasury ETF positions |
| **Current Portfolio Value** | `$101,926.62` | As of November 30, 2026 |
| **Total Unrealized Gain** | `+$1,926.62` | `+1.93%` cumulative simple return |
| **Mean Monthly Return** | `0.32%` | Arithmetic average across 12 monthly periods |
| **Annualized Return (CAGR)** | `2.98%` | Compound annual growth rate over the tracking window |
| **Monthly Volatility** | `4.19%` | Sample standard deviation of monthly portfolio returns |
| **Annualized Volatility** | `14.51%` | Scaled from monthly standard deviation ($\sigma \times \sqrt{12}$) |
| **Maximum Drawdown** | `-7.34%` | Peak-to-trough decline recorded in March 2026 |

### Asset Allocation Breakdown

| Asset Class | Tickers Included | Market Value (`$`) | Portfolio Weight |
| :--- | :--- | :--- | :--- |
| **Equities** | `AAPL`, `NVDA`, `MSFT`, `JPM` | `$62,717.08` | `61.53%` |
| **T-Bill / Cash-Eq** | `SGOV` (iShares 0-3 Month Treasury Bond ETF) | `$20,007.95` | `19.63%` |
| **Bonds** | `IEF` (iShares 7-10 Year Treasury Bond ETF) | `$19,201.59` | `18.84%` |
| **Total** | **6 Holdings** | **`$101,926.62`** | **`100.00%`** |

---

## Skills & Financial Concepts Demonstrated

* **Excel Modeling & Lookups:** Dynamic price retrieval with `XLOOKUP`, conditional aggregation via `SUMIFS`, weighted return computation with `SUMPRODUCT`, and clean drawdown formulas (`MIN`).
* **Data Summarization & Visualization:** Multi-level PivotTables grouping holdings by asset class and ticker, paired with executive dashboard charts.
* **Financial Mathematics:** Time-series return calculation, geometric compounding (CAGR), annualized volatility scaling ($\sigma \times \sqrt{12}$), and running peak drawdown analysis.

---

## How to Use

1. Download `US_Multi_Asset_Portfolio_Tracker.xlsx` from this repository.
2. Open the workbook in **Microsoft Excel** (Microsoft 365 or Excel 2021+ recommended for `XLOOKUP` and built-in Stocks data type integration).
3. Update monthly closing prices in the `Market Data` tab or adjust position quantities in `Holdings Tracker`—all risk metrics, PivotTables (via **Data > Refresh All**), and dashboard KPIs will recalculate automatically.
