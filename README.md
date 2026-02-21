# Trader Behavior vs Market Sentiment Analysis

## Objective
Analyze the relationship between Bitcoin Fear/Greed sentiment and trader performance on Hyperliquid.

## Project Structure
- notebooks/analysis.ipynb → Full analysis
- data/ → Input datasets
- outputs/ → Charts
- requirements.txt → Dependencies

## Key Insights
- Extreme Greed shows highest average profitability.
- Extreme Fear shows highest volatility.
- High performers thrive in bullish sentiment.
- Low performers underperform during Greed.

## Strategy Ideas
1. Allocate capital dynamically based on trader segment and sentiment.
2. Enable volatility-driven strategies during Extreme Fear.

## How to Run
1. Create virtual environment
2. pip install -r requirements.txt
3. Open notebooks/analysis.ipynb