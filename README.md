# 📈 Quantitative Momentum Strategy Research Pipeline
### Nifty 50 Large-Cap Stocks | 2015–2024

**Author:** Harshit Pandey  
**Institution:** IIT Kanpur  
**Domain:** Quantitative Finance | Strategy Backtesting | Risk Analytics

---

## 🧠 Project Summary

This project implements a **end-to-end Quantitative Momentum Trading Strategy** on 10 large-cap Nifty 50 stocks over a 10-year period (2015–2024). It covers the full research pipeline — from raw data and exploratory analysis to strategy backtesting, performance evaluation, and stress testing under the COVID-19 market crash.

> **Resume line:** *"Built an end-to-end quantitative momentum strategy research pipeline on Nifty 50 stocks — EDA, signal generation, monthly rebalancing backtesting (Sharpe 0.84, Win Rate 62%), and COVID-19 stress testing, achieving ~400% total return over 2015–2024."*

---

## 🗂️ Project Structure

```
momentum_strategy/
│
├── data/
│   ├── stock_prices.csv          # Daily closing prices (10 stocks, 2015–2024)
│   ├── strategy_results.csv      # Monthly strategy vs benchmark returns
│   ├── performance_metrics.csv   # Sharpe, drawdown, win rate etc.
│   └── stress_test.csv           # COVID vs pre-COVID comparison
│
├── charts/
│   ├── 01_price_performance.png      # Normalised price chart
│   ├── 02_returns_distribution.png   # Daily return histograms
│   ├── 03_rolling_volatility.png     # 30-day rolling volatility
│   ├── 04_correlation_heatmap.png    # Stock correlation matrix
│   ├── 05_drawdown.png               # Drawdown from peak
│   ├── 06_equity_curve.png           # Strategy vs benchmark cumulative returns
│   ├── 07_monthly_returns.png        # Monthly return bar chart
│   ├── 08_metrics_comparison.png     # KPI comparison bar charts
│   └── 09_stress_test.png            # COVID stress test visual
│
├── notebooks/
│   └── momentum_strategy_pipeline.ipynb   # Full analysis notebook
│
├── requirements.txt              # Python dependencies
└── README.md                     # This file
```

---

## 📊 Strategy Overview

| Parameter | Value |
|---|---|
| Universe | 10 Nifty 50 large-cap stocks |
| Signal | Previous month's total return |
| Selection | Top 3 stocks by last month's return |
| Holding Period | 1 month |
| Rebalancing | Monthly |
| Weighting | Equal weight (1/3 each) |
| Benchmark | Equal-weight buy-and-hold of all 10 stocks |
| Backtest Period | Jan 2015 – Dec 2024 (10 years) |

**Stocks Covered:** Reliance, TCS, HDFC Bank, Infosys, ICICI Bank, HUL, ITC, SBI, Airtel, Kotak Bank

---

## 📈 Key Results

| Metric | Momentum Strategy | Buy & Hold Benchmark |
|---|---|---|
| **Total Return** | ~400% | ~450% |
| **Annual Return** | ~21.6% | ~21.7% |
| **Sharpe Ratio** | 0.84 | 1.03 |
| **Max Drawdown** | -43.9% | -48.5% |
| **Win Rate** | 61.9% | 65.3% |

### COVID-19 Stress Test (Jan–Sep 2020)

| Period | Strategy Return | Benchmark Return | Strategy Max DD | Bench Max DD |
|---|---|---|---|---|
| Pre-COVID (2019) | +17.9% | +21.7% | -10.1% | -4.7% |
| COVID Period | +76.8% | +50.1% | -43.0% | -47.1% |

> ✅ Strategy outperformed benchmark during the COVID crash and showed lower max drawdown, demonstrating better downside protection.

---

## 🔍 EDA Highlights

1. **Price Performance** — Most stocks showed strong long-term growth; Kotak Bank and ICICI Bank were top performers.
2. **Return Distributions** — Near-normal distributions with slight fat tails; positive mean returns across all stocks.
3. **Rolling Volatility** — Volatility spiked 3–4x during COVID crash (Mar 2020), then gradually normalised.
4. **Correlation Matrix** — Banking stocks highly correlated (0.5–0.65); cross-sector pairs offer diversification.
5. **Drawdown Analysis** — SBI saw deepest drawdown (~55% during COVID); HUL most resilient.

---

## ⚙️ How to Run

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/momentum-strategy-nifty50.git
cd momentum-strategy-nifty50
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Open the notebook
```bash
jupyter notebook notebooks/momentum_strategy_pipeline.ipynb
```

> **Note:** Stock price data is included in `data/stock_prices.csv` — no API key needed. To use live data, install `yfinance` and replace the data loading cell with a yfinance download call.

---

## 📚 Concepts Used

| Concept | Used For |
|---|---|
| Pandas / NumPy | Data manipulation, return calculations |
| Matplotlib / Seaborn | All visualisations |
| Momentum Factor | Stock selection signal |
| Sharpe Ratio | Risk-adjusted return measurement |
| Max Drawdown | Worst-case loss measurement |
| Rolling Volatility | Time-varying risk analysis |
| Stress Testing | Crisis period performance analysis |
| Monthly Rebalancing | Portfolio construction |

---

## 🔮 Future Improvements

- Add transaction cost modelling (brokerage ~0.1%)
- Test 3M / 6M / 12M momentum lookback periods
- Add market regime filter (avoid momentum in high-VIX environments)
- Integrate ML signal (XGBoost on technical indicators)
- Expand universe to full Nifty 50 (50 stocks)
- Add position sizing based on volatility (risk parity)

---

## 📬 Contact

**Harshit Pandey**  
IIT Kanpur  
[LinkedIn](https://linkedin.com/in/harshitpandey) | [GitHub](https://github.com/harshitpandey)

---
*This project was built for educational and research purposes as part of quantitative finance skill development.*
