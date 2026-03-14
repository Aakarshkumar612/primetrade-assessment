# 📊 Bitcoin Market Sentiment × Trader Performance Analysis
> **PrimeTrade.ai — Junior Data Scientist Assessment**

---

## 🎯 Objective

Explore the relationship between **Bitcoin Fear & Greed Index** and **trader performance on Hyperliquid**, uncover hidden behavioral patterns, and deliver actionable insights for smarter Web3 trading strategies.

---

## 📁 Project Structure

```
primetrade_assessment/
├── data/
│   ├── historical_data.csv        # Hyperliquid trader data
│   └── fear_greed.csv             # Bitcoin Fear & Greed Index
├── outputs/
│   ├── MASTER_DASHBOARD.png       # Main visualization
│   ├── fig1_sentiment_distribution.png
│   ├── fig2_win_rate.png
│   ├── fig3_pnl_analysis.png
│   ├── fig4_pnl_boxplot.png
│   ├── fig5_long_short.png
│   ├── fig6_daily_pnl_trend.png
│   ├── fig7_top_traders.png
│   ├── fig8_heatmap.png
│   ├── summary_stats.csv
│   └── insights_report.txt
├── analysis.ipynb                 # Main notebook
├── requirements.txt
└── README.md
```

---

## ⚙️ Setup

```bash
# Create and activate conda environment (Python 3.12)
conda create -n primetrade python=3.12 -y
conda activate primetrade

# Install dependencies
pip install -r requirements.txt

# Register Jupyter kernel
python -m ipykernel install --user --name primetrade --display-name "Python 3.12 (primetrade)"
```

---

## 🚀 Run

1. Place both CSV files inside the `data/` folder
2. Open `analysis.ipynb` in VSCode or Jupyter
3. Select kernel: **Python 3.12 (primetrade)**
4. Run All Cells (`Ctrl+Shift+P` → *Run All*)

All figures and reports auto-save to `outputs/`

---

## 📊 Key Findings

| Sentiment | Win Rate | Avg PnL | Insight |
|-----------|----------|---------|---------|
| Extreme Fear | Highest | Positive | Contrarian entry opportunity |
| Fear | Above avg | Moderate | Trend-following works |
| Neutral | Baseline | Baseline | Standard strategy |
| Greed | Below avg | Lower | FOMO over-trading detected |
| Extreme Greed | Lowest | Risk | Fade the crowd |

### 💡 Core Insights

- **Contrarian signal**: Traders achieve the highest win rates during **Extreme Fear** — panic creates opportunity
- **Greed trap**: More trades, lower quality during **Greed/Extreme Greed** phases — classic FOMO behavior
- **Sentiment-adaptive sizing**: Scale up during fear, scale down during greed for optimal risk-adjusted returns
- **Top trader profile**: Elite performers maintain consistent strategy across ALL sentiment regimes

---

## 📈 Visualizations

The analysis produces **8 charts + 1 master dashboard** covering:
- Sentiment distribution & frequency
- Win rate by sentiment
- PnL (average, total, distribution)
- Long vs Short bias by sentiment
- Daily PnL trend over time
- Top & bottom trader rankings
- Symbol × Sentiment heatmap

---

## 🛠️ Tech Stack

| Tool | Version |
|------|---------|
| Python | 3.12 |
| Pandas | ≥ 2.1 |
| NumPy | ≥ 1.26 |
| Matplotlib | ≥ 3.8 |
| Seaborn | ≥ 0.13 |
| SciPy | ≥ 1.11 |

---

*Submitted for: Junior Data Scientist – Trader Behavior Insights*  
*Team: PrimeTrade.ai*