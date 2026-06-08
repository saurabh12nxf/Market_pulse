# Trader Performance vs Market Sentiment Analysis

## Overview

This project explores the relationship between cryptocurrency market sentiment and trader performance using the Bitcoin Fear & Greed Index and Hyperliquid historical trading data.

The objective is to understand how different market conditions (Fear, Greed, Extreme Fear, Extreme Greed, and Neutral) influence trading activity, profitability, win rates, and trader behavior.

## Dataset

* Fear & Greed Index Dataset
* Hyperliquid Historical Trading Dataset

## Tools Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn

## Analysis Performed

* Data Cleaning and Validation
* Dataset Merging using Date
* Trade Count Analysis
* Average and Total PnL Analysis
* Win Rate Analysis
* BUY vs SELL Performance
* Coin-wise Performance Analysis
* Trade Size and Risk Analysis

## Key Findings

* Fear periods showed the highest trading activity and total profit.
* Extreme Greed delivered the highest average profit and win rate.
* BUY trades performed better during Fear periods.
* SELL trades performed better during Extreme Greed periods.
* SOL was one of the most profitable assets across multiple sentiment categories.

## Project Structure

```text
data/
├── fear_greed_index.csv
├── historical_data.csv

images/
├── charts

notebooks/
├── analysis.ipynb

report.pdf
README.md
```

## Author

Saurabh Singh
