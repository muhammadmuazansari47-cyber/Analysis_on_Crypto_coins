BIG Data Analytics Project Crypto Data Analysis (2018) Crypto Coin Analysis - Big Data Analytics Project

 Project Overview A comprehensive cryptocurrency analysis project that performs ETL, data engineering, and analytical insights on 23 major cryptocurrencies. The project processes historical price data to extract meaningful patterns, trends, and investment insights.

 Objectives

Perform ETL (Extract, Transform, Load) on cryptocurrency data
Create feature-rich SQLite database with engineered features
Analyze price trends, volatility, and market patterns
Generate actionable insights for investment decisions
Create interactive dashboards and visualizations
 Project Structure

project_root/ ├── data_raw/ # Original CSV files (23 cryptocurrencies) ├── sqlite/ │ └── crypto.db # SQLite database with fact and enriched tables ├── notebooks/ │ ├── etl_sqlite.ipynb # ETL pipeline: CSV → SQLite │ ├── Crypto Analysis Notebook.ipynb # Basic statistical analysis │ ├── Dashboard.ipynb # Interactive visualizations │ ├── Advanced_analytics.ipynb # Advanced analysis (Sharpe ratio, moving averages) │ └── Analysis Reports of Crypto.ipynb # Report generation ├── reports/ │ ├── crypto_summary.xlsx # Summary statistics │ ├── correlation_matrix.xlsx # Correlation analysis │ ├── top_gainers_losers_3months.csv │ ├── marketcap_correlations.csv │ └── visualizations/ # Generated charts and graphs ├── src/ # Source code modules └── README.md # This file

 Datasets Analyzed  The project analyzes 23 major cryptocurrencies:  Bitcoin (BTC), Ethereum (ETH), Binance Coin (BNB)  Cardano (ADA), Ripple (XRP), Dogecoin (DOGE)  Solana (SOL), Polkadot (DOT), Litecoin (LTC)  Chainlink (LINK), Stellar (XLM), Tether (USDT)  And 11 more major cryptocurrencies

Total Data Points: 37,082 daily records across all cryptocurrencies

 Technologies Used  Python 3.8+  Pandas - Data manipulation and analysis  SQLite - Database management  Matplotlib & Seaborn - Static visualizations  Plotly - Interactive visualizations  Jupyter Notebook - Analysis environment

🔧 Installation & Setup

Prerequisites  Python 3.8 or higher  Git (for cloning repository)

Step 1: Create Virtual Environment (Optional but Recommended) bash Windows python -m venv venv venv\Scripts\activate

Mac/Linux python3 -m venv venv source venv/bin/activate

Step 2: Install Dependencies bash pip install -r requirements.txt

If requirements.txt doesn't exist, install manually: bash pip install pandas numpy matplotlib seaborn plotly jupyter sqlite3 scikit-learn

Step 3: Prepare Data

Place your CSV files in the data_raw/ directory
Ensure files follow naming pattern: coin_[Name].csv
 Running the Analysis

Option 1: Run Complete Pipeline (Recommended) Execute notebooks in this order:

ETL Process (notebooks/etl_sqlite.ipynb) python

Creates database and loads data
Basic Analysis (notebooks/Crypto Analysis Notebook.ipynb) python

Generates summary statistics and insights
Advanced Analytics (notebooks/Advanced_analytics.ipynb) python

Risk analysis, moving averages, Sharpe ratios
Dashboard (notebooks/Dashboard.ipynb) python

Interactive visualizations
Reports (notebooks/Analysis Reports of Crypto.ipynb) python

Generates Excel reports and final summaries
Option 2: Run Individual Components python

Import and run specific functions
from src.etl_sqlite import run_etl from src.analysis_sql import generate_reports

run_etl() # Run complete ETL pipeline generate_reports() # Generate analysis reports

 Key Features

ETL Pipeline  Automated CSV ingestion and cleaning  Feature engineering (20+ new features)  SQLite database creation with optimized schema

Feature Engineering  Temporal Features: Year, Month, Day, Weekday, Season  Financial Metrics: Daily returns, volatility, price changes  Market Features: Market cap categories, volume trends  Technical Indicators: Moving averages, percentage changes

Analysis Capabilities  Performance Analysis: Top gainers/losers, Sharpe ratios  Correlation Analysis: Market cap, volume, price relationships  Risk Analysis: Volatility metrics, drawdown analysis  Trend Analysis: Moving averages, market regimes

Visualization Suite  Interactive price trend charts  Correlation heatmaps  Volume-price relationship scatter plots  Market cap distribution charts  Time series analysis

 Generated Reports

Statistical Reports (reports/)  crypto_summary.xlsx: Summary statistics for all cryptocurrencies  correlation_matrix.xlsx: Correlation between major cryptos  top_gainers_losers_3months.csv: Performance ranking  marketcap_correlations.csv: Market cap impact analysis

Visual Reports (reports/visualizations/)  price_vs_marketcap.png: Price vs market cap relationship  return_vs_volume.png: Returns vs trading volume  marketcap_distribution.png: Market cap rankings  correlation_heatmap.png: Feature correlations  time_series_analysis.png: BTC/ETH trends

 Key Insights Discovered

Market Patterns  Strong positive correlation between market cap and price stability  Higher trading volume correlates with lower volatility  Seasonal patterns observed in cryptocurrency returns

Risk-Return Profile  Small-cap cryptocurrencies offer higher returns but with increased risk  Large-cap coins (BTC, ETH) provide more stable returns  Optimal risk-adjusted returns found in mid-cap range

Trading Insights  Volume spikes often precede significant price movements  Market cap is a stronger predictor of stability than trading volume  Diversification across market cap categories reduces portfolio risk

 Database Schema

Table: fact_crypto_enriched | Column | Type | Description | | sno | INTEGER | Serial number | | name | TEXT | Cryptocurrency name | | symbol | TEXT | Trading symbol | | date | DATETIME | Trading date | | high | REAL | Daily high price | | low | REAL | Daily low price | | open | REAL | Opening price | | close | REAL | Closing price | | volume | REAL | Trading volume | | marketcap | REAL | Market capitalization | | trade_date | DATE | Date component | | trade_time | TIME | Time component | | price_change | REAL | Daily price change | | pct_change | REAL | Percentage change | | volatility | REAL | Daily volatility (high-low) | | year | TEXT | Year | | month | TEXT | Month | | day | TEXT | Day | | weekday | TEXT | Weekday (0-6) | | season | TEXT | Season (Winter, Spring, Summer, Fall) |

 Usage Examples

Query Top Performing Cryptocurrencies sql SELECT name, symbol, AVG(pct_change) as avg_daily_return, COUNT(*) as days_traded FROM fact_crypto_enriched GROUP BY name, symbol ORDER BY avg_daily_return DESC LIMIT 10;

Analyze Market Cap Impact python

Python analysis example
import sqlite3 import pandas as pd

conn = sqlite3.connect('sqlite/crypto.db') df = pd.read_sql_query(""" SELECT symbol, marketcap, pct_change, volume FROM fact_crypto_enriched WHERE marketcap > 0 """, conn)

Calculate correlations
correlation = df[['marketcap', 'pct_change', 'volume']].corr() print(correlation)
