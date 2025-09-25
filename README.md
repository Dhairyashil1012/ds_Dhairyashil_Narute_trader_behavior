# Trader Behavior Insights – Sentiment Analysis

## Author
Dhairyashil Narute
Email: dknarute1012@gmail.com  
Date: 25-09-2025

---

## Project Overview
This project explores the relationship between Bitcoin market sentiment and trader performance.  
It uses two primary datasets:

1. Bitcoin Market Sentiment Dataset
   - Columns: `Date`, `Classification` (Fear/Greed)  
   - Source: Fear & Greed Index

2. Historical Trader Data from Hyperliquid
   - Columns: account, symbol (coin), execution price, size, side, time, start position, closed PnL, leverage, etc.  

Objective:
Analyze how market sentiment influences trader behavior, uncover hidden patterns, and provide actionable insights for smarter trading strategies.

---

## Folder Structure
ds_Dhairyashil_Narute/
├── notebook_1.ipynb # Main Colab notebook with analysis
├── csv_files/ # Raw and processed CSV files
│ ├── fear_greed_index.csv
│ └── historical_data.csv
├── outputs/ # Visualizations and charts
│ ├── fear_greed_trend.png
│ ├── scatter_fgi_relationships.png
│ ├── correlation_heatmap.png
│ └── boxplot_sentiment_effects.png
├── ds_report.pdf # Final summarized insights
└── README.md # This file




---

## Data Preprocessing
- Converted timestamps to `datetime` format.  
- Handled missing values in trading and sentiment datasets.  
- Aggregated historical trades by day (`daily_volume_usd`, `avg_closed_pnl`, `trade_count`).  
- Merged with Fear & Greed Index to align trading activity with market sentiment.

---

## Exploratory Data Analysis (EDA)
- Plotted trends of Fear & Greed Index over time.  
- Visualized daily trading activity vs market sentiment.  
- Calculated correlations between sentiment value and trading metrics.  

Key Visualizations:
- `fear_greed_trend.png` → Trend of market sentiment  
- `scatter_fgi_relationships.png` → Scatter plot of volume vs sentiment  
- `correlation_heatmap.png` → Correlation between sentiment and trading metrics  
- `boxplot_sentiment_effects.png` → Distribution of volume & PnL across Fear/Greed phases  

---

## Statistical Analysis
- Grouped trading metrics by sentiment classification (`Fear`, `Greed`, etc.).  
- Performed T-test comparing Fear vs Greed daily trading volume:  
  - T-statistic: 4.343  
  - P-value: 0.00003  
  - Conclusion: Trading volume differs significantly under different sentiment regimes.

---

## Key Insights
- Market sentiment strongly influences trading volume.
- Traders behave differently during Fear vs Greed periods.  
- Insights can be used to design smarter trading strategies (e.g., contrarian trades during Fear, momentum trades during Greed).

---

## How to Run
1. Open `notebook_1.ipynb` in Google Colab.  
2. Ensure all CSV files are in `csv_files/`.  
3. Run all cells sequentially to reproduce the analysis.  
4. Generated plots will be stored in `outputs/`.  
5. Final report available as `ds_report.pdf`.

---

## Future Work
- Multi-factor regression to model trader performance based on sentiment and market indicators.  
- Trader segmentation based on performance patterns.  
- Backtesting trading strategies derived from sentiment insights.

---

## References
- Fear & Greed Index: [Source](https://alternative.me/crypto/fear-and-greed-index/)  
- Hyperliquid Historical Trade Data: Provided dataset
