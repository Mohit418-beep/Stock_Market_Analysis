A powerful and customizable Stock Market Analysis Tool built using Python.
This project fetches live market data, computes technical indicators, generates professional analysis reports, and visualizes stock trends.

🚀 Features
📥 Live Stock Data Fetching

Fetches historical stock data using Yahoo Finance (yfinance)

Supports multiple time periods → 1mo, 3mo, 6mo, 1y, 2y, 5y, ytd, etc.

📊 Technical Indicators Included

✔️ 20-day, 50-day, 200-day Moving Averages

✔️ RSI (Relative Strength Index)

✔️ MACD & Signal Line

✔️ Bollinger Bands

✔️ Daily Returns

✔️ Rolling Volatility

📉 Built-in Visualizations

Stock Price Trend + Moving Averages

Trading Volume Chart

RSI Indicator

MACD Plot

Bollinger Bands Visualization

Volatility Chart

Daily Return distribution

 Performance Metrics Report

Automatically prints:

Total Return

Annualized Return

Sharpe Ratio

Daily Volatility

Max Gain / Max Loss

52-Week High / Low

RSI Signal (Overbought / Oversold)

Trend (Bullish / Bearish)

 Code Overview
StockAnalyzer Class
Method	Description
fetch_data()	Fetches stock data & company info
calculate_technical_indicators()	Calculates MA, RSI, MACD, Bollinger Bands
plot_price_trend()	Shows price + MA graph
plot_technical_indicators()	RSI, MACD, BB, Volatility
plot_returns_analysis()	Trend & distribution of daily returns
calculate_performance_metrics()	Sharpe ratio, returns, volatility
generate_report()	Detailed stock analysis

🛠️ Technologies Used

Python 3

yfinance

pandas

NumPy

matplotlib

seaborn
