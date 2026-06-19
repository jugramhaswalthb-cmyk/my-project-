# NIFTY 50 Portfolio Optimizer

**Quantitative Asset Allocation Engine using Modern Portfolio Theory, Monte Carlo Simulation, and Risk Analytics on NIFTY 50 Constituents**

---

## 1. Project Overview

The NIFTY 50 Portfolio Optimizer is a quantitative finance engine that builds, tests, and visualizes optimal capital allocation strategies across NIFTY 50 index constituents. It pulls historical price data, engineers risk/return features, and applies Modern Portfolio Theory (MPT), Monte Carlo simulation, and convex optimization to identify portfolios that maximize risk-adjusted return (Sharpe Ratio), minimize volatility, or hit a target return with minimum risk.

The system outputs an **Efficient Frontier**, an **optimal weight allocation**, a full **backtest** against the NIFTY 50 index itself, and a battery of **institutional-grade risk metrics** (Sharpe, Sortino, Max Drawdown, VaR, CVaR, Beta, Alpha).

It is built to run end-to-end in **Google Colab** with zero local setup, using free data sources (`yfinance`), and is structured so it can be lifted into a production repo with minimal refactoring.

---

## 2. Real-World Finance Use Case

This mirrors what buy-side quant teams, robo-advisors, and wealth management desks do daily:

| Real-world role | How this project maps to it |
|---|---|
| **Portfolio Manager** | Decides how to allocate capital across 50 large-cap Indian equities to maximize return per unit of risk |
| **Robo-advisory platform** (e.g. Zerodha's smallcase logic, Groww baskets) | Automated weight allocation based on investor risk profile |
| **Risk Desk** | Needs VaR/CVaR and drawdown numbers before a portfolio is approved |
| **Quant Researcher** | Backtests whether an optimized portfolio actually beats a passive index (NIFTY 50 itself) out-of-sample |
| **Asset Management Company (AMC)** | Justifying fund construction methodology to SEBI/investors using quantitative rationale rather than discretion |

This is the same workflow used to construct **smart-beta funds**, **factor portfolios**, and **multi-asset model portfolios** — just scoped to a well-known, liquid, retail-recognizable universe (NIFTY 50), which makes it ideal for a portfolio piece recruiters and interviewers will actually understand.

---

## 3. System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         DATA LAYER                                  │
│  yfinance API → Raw OHLCV (50 tickers, 5-10yr daily) → Cache (CSV)  │
└───────────────────────────────┬───────────────────────────────────-─┘
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    CLEANING & FEATURE LAYER                         │
│  Missing-data handling → Adjusted Close → Daily/Log Returns →       │
│  Annualized Return & Covariance Matrix → Correlation Matrix         │
└───────────────────────────────┬──────────────────────────────────-──┘
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       MODELING LAYER                                │
│  ┌─────────────────┐  ┌──────────────────┐  ┌────────────────────┐  │
│  │ Monte Carlo      │  │ Convex            │  │ Risk Parity /      │ │
│  │ Simulation       │  │ Optimization       │ │ Min-Variance       │ │
│  │ (10,000 ports)   │  │ (SciPy SLSQP)      │ │ (closed-form)      │ │
│  └─────────────────┘  └──────────────────┘  └────────────────────┘  │
└───────────────────────────────┬──────────────────────────────────-──┘
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     EVALUATION LAYER                                │
│  Backtest optimal weights vs NIFTY 50 → Sharpe, Sortino, Beta,       │
│  Alpha, Max Drawdown, VaR, CVaR → Rolling performance windows        │
└───────────────────────────────┬──────────────────────────────────-──┘
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                  PRESENTATION / DASHBOARD LAYER                     │
│  Efficient Frontier plot → Allocation pie/bar → Drawdown chart →     │
│  Correlation heatmap → Cumulative return vs benchmark →             │
│  Exportable summary report (CSV/PNG)                                │
└─────────────────────────────────────────────────────────────────────┘
```

**Design principle:** each layer is a pure function of the layer before it (data → features → models → metrics → plots), so any layer can be swapped (e.g. swap `yfinance` for a Bloomberg/NSE paid feed later) without touching the rest.

---

## 4. Required APIs and Data Sources

| Source | Purpose | Notes |
|---|---|---|
| **`yfinance`** (Yahoo Finance) | Primary OHLCV data for all 50 NIFTY constituents + `^NSEI` (NIFTY 50 index) as benchmark | Free, no API key, ticker format `RELIANCE.NS`, `TCS.NS` etc. |
| **NSE India (`nseindia.com`)** | Optional — official NIFTY 50 constituent list & sector weights | Requires session headers/cookies; used only for periodic constituent refresh, not live pulls |
| **RBI / FRED (optional)** | Risk-free rate (91-day T-Bill yield) for Sharpe Ratio precision | Can default to a static assumption (e.g. 7%) if not pulled live |
| **NSE Sector Classification CSV** (optional, static) | Sector tagging for diversification visualization | Can be hardcoded as a dictionary for the 50 stocks |

> The notebook is designed to run with **only `yfinance`**, no API key required, so it works immediately in a fresh Colab session.

---

## 5. Required Python Libraries

```
yfinance          # market data
pandas            # data wrangling
numpy             # numerical computing
scipy             # convex optimization (SLSQP)
matplotlib        # core plotting
seaborn           # statistical visualization (heatmaps)
plotly            # interactive efficient frontier / dashboard
cvxpy             # (optional, alternative optimizer) convex portfolio optimization
tabulate          # clean console/metric tables
tqdm              # progress bars for Monte Carlo loops
```

---

## 6. Folder/File Structure

Even though this runs in a single Colab notebook, structuring it this way (and mirroring it with comment-block "files" inside the notebook) makes it trivial to lift into a real repo:

```
nifty50-portfolio-optimizer/
│
├── README.md                      # Project overview, screenshots, how to run
├── PROJECT.md                     # This document
├── requirements.txt               # Pinned dependency versions
├── NIFTY50_Portfolio_Optimizer.ipynb   # Main Colab notebook (the deliverable)
│
├── data/
│   ├── raw/                       # Cached raw OHLCV pulls (CSV)
│   └── processed/                 # Returns matrix, covariance matrix (CSV)
│
├── src/                           # Same logic as notebook, modularized
│   ├── data_loader.py             # yfinance pull + caching
│   ├── feature_engineering.py     # returns, covariance, annualization
│   ├── optimizer.py               # Monte Carlo + SciPy SLSQP optimization
│   ├── risk_metrics.py            # Sharpe, Sortino, VaR, CVaR, Drawdown
│   └── visualize.py                # all chart functions
│
├── outputs/
│   ├── efficient_frontier.png
│   ├── allocation_pie.png
│   ├── correlation_heatmap.png
│   ├── drawdown_chart.png
│   ├── cumulative_returns.png
│   └── portfolio_summary.csv
│
└── tests/
    └── test_optimizer.py          # sanity checks: weights sum to 1, bounds respected
```

---

## 7. Step-by-Step Build Guide

1. **Environment setup** — install/import libraries, set plotting style, set random seed for reproducibility.
2. **Define universe** — hardcode the 50 NIFTY tickers (`.NS` suffix) + benchmark `^NSEI`.
3. **Pull data** — download 5–10 years of daily adjusted close prices via `yfinance`, with retry logic and caching.
4. **Clean data** — forward-fill small gaps, drop tickers with excessive missing data (e.g. recent listings), align all series to a common date index.
5. **Engineer features** — compute daily log returns, annualized mean returns, annualized covariance matrix, correlation matrix.
6. **Monte Carlo simulation** — generate N random portfolios (random weights summing to 1), compute return/volatility/Sharpe for each, plot the cloud → visual Efficient Frontier.
7. **Mathematical optimization** — use `scipy.optimize.minimize` (SLSQP) to solve for:
   - Maximum Sharpe Ratio portfolio
   - Minimum Volatility portfolio
   - Efficient frontier curve (target-return sweep)
8. **Backtest** — apply optimal weights to historical returns out-of-sample (train/test split), compare cumulative growth vs NIFTY 50 index.
9. **Compute risk metrics** — Sharpe, Sortino, Beta, Alpha, Max Drawdown, VaR (historical + parametric), CVaR.
10. **Visualize** — efficient frontier, allocation breakdown, correlation heatmap, drawdown curve, cumulative return comparison.
11. **Export** — save weights, metrics, and charts to `outputs/` for the GitHub README.
12. **Document** — auto-generate a summary table (`tabulate`) printed at the end of the notebook for quick screenshotting.

---

## 8. Data Collection Pipeline

```
[Ticker List: 50 stocks + benchmark]
        │
        ▼
[yfinance.download() — batched, with retry + exponential backoff]
        │
        ▼
[Validate: check for empty frames / delisted tickers]
        │
        ▼
[Cache to CSV (data/raw/) so reruns don't re-hit the API]
        │
        ▼
[Merge into single wide DataFrame: rows=dates, cols=tickers, values=Adj Close]
```

Key engineering decisions:
- **Batch downloads** (not 50 sequential calls) to minimize rate-limiting.
- **Retry with backoff** since Yahoo Finance occasionally throttles or times out.
- **Caching layer** so the notebook is rerunnable without re-downloading every time (important in Colab where sessions reset).

---

## 9. Data Cleaning & Feature Engineering

| Step | Method |
|---|---|
| Missing values | Forward-fill ≤5 consecutive days; drop ticker if >5% of history missing |
| Survivorship check | Drop any ticker with less history than the lookback window requires |
| Returns | Log returns: `r_t = ln(P_t / P_t-1)` (additive, time-consistent for annualization) |
| Annualization | Mean daily return × 252; covariance × 252 |
| Outlier handling | Winsorize extreme daily return outliers (e.g. >±20%) caused by stock splits/data errors not adjusted by yfinance |
| Correlation matrix | Pearson correlation on daily log returns, used for diversification visualization |

---

## 10. Core Models/Algorithms

### A. Monte Carlo Simulation (exploratory)
Randomly generates 10,000+ weight vectors (Dirichlet-style normalization), computes portfolio return/volatility/Sharpe for each — gives a visual scatter of the achievable risk-return space.

### B. Mean-Variance Optimization (Markowitz, 1952)
```
maximize   Sharpe = (w'μ - r_f) / sqrt(w'Σw)
subject to  Σw = 1,  0 ≤ w_i ≤ w_max
```
Solved via `scipy.optimize.minimize` (SLSQP) — the analytical, not just sampled, optimum.

### C. Minimum Variance Portfolio
```
minimize   w'Σw
subject to  Σw = 1,  0 ≤ w_i ≤ w_max
```

### D. Efficient Frontier Construction
Sweep target returns from min to max achievable return; for each, solve minimum-variance subject to that return constraint → trace the frontier curve analytically (not just the Monte Carlo cloud).

### E. (Optional upgrade) Risk Parity
Equal risk-contribution allocation, solved via iterative numerical methods — included as a stretch model.

---

## 11. Visualizations & Dashboard Components

1. **Efficient Frontier scatter** — Monte Carlo cloud (colored by Sharpe Ratio) + analytical frontier curve overlaid + marked Max-Sharpe and Min-Vol points.
2. **Optimal Allocation Pie/Bar Chart** — top holdings by weight for the Max-Sharpe portfolio.
3. **Correlation Heatmap** — seaborn heatmap across all 50 stocks (diversification visual).
4. **Cumulative Returns Line Chart** — optimized portfolio vs NIFTY 50 index, out-of-sample.
5. **Drawdown Chart** — underwater equity curve showing peak-to-trough declines.
6. **Risk Metrics Summary Table** — Sharpe, Sortino, Beta, Alpha, Max DD, VaR, CVaR, side-by-side: Optimized Portfolio vs Index vs Equal-Weight baseline.
7. **(Interactive, Plotly)** Hoverable efficient frontier — for the GitHub README, can be exported as an HTML widget.

---

## 12. Performance Metrics

| Metric | Formula / Method | What it tells you |
|---|---|---|
| **Annualized Return** | `mean(daily returns) × 252` | Headline growth rate |
| **Annualized Volatility** | `std(daily returns) × sqrt(252)` | Total risk |
| **Sharpe Ratio** | `(R_p - R_f) / σ_p` | Return per unit of total risk |
| **Sortino Ratio** | `(R_p - R_f) / σ_downside` | Return per unit of *downside* risk only |
| **Max Drawdown** | `min((P_t - peak_t) / peak_t)` | Worst peak-to-trough capital loss |
| **Calmar Ratio** | `Annualized Return / |Max Drawdown|` | Return relative to worst-case loss |
| **Beta (vs NIFTY 50)** | `Cov(R_p, R_m) / Var(R_m)` | Systematic risk relative to market |
| **Alpha (Jensen's)** | `R_p - [R_f + β(R_m - R_f)]` | Excess return beyond what beta predicts (CAPM) |
| **Value at Risk (95%)** | Historical & parametric (Cornish-Fisher) | Expected worst-case daily loss at 95% confidence |
| **Conditional VaR (95%)** | Mean loss *beyond* the VaR threshold | Tail-risk severity |

All metrics computed for: **(a)** Max-Sharpe Optimized Portfolio, **(b)** Min-Variance Portfolio, **(c)** Equal-Weight Baseline, **(d)** NIFTY 50 Index — printed side-by-side for direct comparison.

---

## 13. Final Deliverables

- A single, runnable **Colab notebook** (`NIFTY50_Portfolio_Optimizer.ipynb`) with clearly labeled cells
- **6 exported charts** (PNG) ready to drop into a GitHub README
- A **metrics summary CSV** comparing optimized vs benchmark vs equal-weight
- A **GitHub-ready README** template (this document doubles as source material for it)
- Modular **`src/` equivalents** described for anyone who wants to convert this into a proper installable package

---

## 14. Resume Description

> **NIFTY 50 Quantitative Portfolio Optimizer** | Python, NumPy, SciPy, yfinance
> Built an end-to-end portfolio construction engine on 50 NIFTY large-cap equities applying Modern Portfolio Theory and convex optimization (SciPy SLSQP) to derive Max-Sharpe and Minimum-Variance portfolios; ran 10,000-iteration Monte Carlo simulations to map the empirical efficient frontier, then backtested optimized allocations out-of-sample against the NIFTY 50 index, improving the Sharpe Ratio by [X]% over equal-weighting while reporting full institutional risk diagnostics (Sortino, Beta, Alpha, Max Drawdown, 95% VaR/CVaR).

*(Fill in the [X]% after you run it on real data — interviewers will ask, so have the real number ready.)*

**Shorter, one-line version:**
> Designed and backtested a Markowitz mean-variance portfolio optimizer on NIFTY 50 equities using Python/SciPy, including Monte Carlo efficient-frontier simulation and full risk analytics (Sharpe, Sortino, VaR/CVaR, Max Drawdown).

---

## 15. Potential Upgrades

| Upgrade | Why it matters |
|---|---|
| **Black-Litterman model** | Incorporate investor views / market-implied returns instead of relying purely on historical means (which are notoriously noisy) |
| **Factor models (Fama-French 3/5-factor, adapted for Indian market)** | Decompose returns into systematic risk factors rather than treating stocks as a black box |
| **Risk Parity / Hierarchical Risk Parity (HRP)** | More robust to estimation error than mean-variance, doesn't require expected return forecasts |
| **Transaction cost & rebalancing model** | Real portfolios can't rebalance for free — add slippage/brokerage drag to make backtests realistic |
| **Walk-forward / rolling-window backtesting** | Single train/test split overstates robustness; rolling reoptimization is closer to live trading |
| **Sector/constituent constraints** | Real funds cap single-stock and single-sector exposure (e.g. SEBI mutual fund limits) — add as optimizer constraints |
| **Live deployment via Streamlit/Dash** | Turn the notebook into an interactive web app where a user can drag risk-tolerance sliders |
| **Multi-asset universe** | Extend beyond equities to NIFTY + Gold ETF + G-Sec bonds for true asset allocation |
| **Machine learning return forecasts** | Replace historical-mean return assumption with LSTM/XGBoost forecasts (with appropriate skepticism about overfitting) |
| **Automated rebalancing alerts** | Cron job that re-runs optimization monthly and emails/Slacks drift-triggered rebalancing signals |
