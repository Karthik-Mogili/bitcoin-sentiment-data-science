# Bitcoin Sentiment vs Trader Performance Analysis

## Project Overview
This project investigates the relationship between Bitcoin market sentiment (Fear & Greed Index) and trader performance on the Hyperliquid platform. By analyzing over 211,000 trade records from 2023-2025, we identify sentiment-driven behaviors and derive actionable trading strategies.

## Key Insights
*   **Counter-Cyclical Trading**: Traders go long more during **Extreme Fear** (53.9%) than **Extreme Greed** (45.9%).
*   **Win Rate**: The highest win rates occur during **Extreme Greed** (44.4%) and **Fear** (44.5%).
*   **Profitability**: Despite lower long ratios, **Extreme Greed** periods yield the highest average PnL per trade.

## Visualizations
The project includes 4 professional charts:
1. **Long vs Short Ratio**: Directional bias across sentiment levels.
2. **Win Rate**: Success rates by market mood.
3. **Average PnL**: Profitability per trade.
4. **Volume Distribution**: Where the most money is being moved.

## Project Structure
* `analyze_trades.py`: Data processing script.
* `visualize_results.py`: Chart generation script.
* `requirements.txt`: Python dependencies.
* `bitcoin_sentiment_analysis_report.md`: Full research report.
* `*.png`: Generated visualizations.

## How to Run
1. Install dependencies: `pip install -r requirements.txt`
2. Place your `trader_data.csv` in the root folder.
3. Run `python analyze_trades.py` then `python visualize_results.py`.

## License
MIT License
