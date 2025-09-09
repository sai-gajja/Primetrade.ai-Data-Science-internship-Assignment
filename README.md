# Primetrade.ai-Data-Science-internship-Assignment
Trader Performance vs Fear-Greed Sentiment Analysis
📋 Assignment Overview
This project analyzes the relationship between Bitcoin market sentiment (Fear-Greed Index) and trader performance data from Hyperliquid to uncover patterns and insights that can drive smarter trading strategies.

🎯 Objective
Explore the correlation between market sentiment and trader performance, identify hidden patterns, and provide actionable insights for trading strategy optimization.

📊 Datasets
1. Bitcoin Market Sentiment Dataset
Source: Fear-Greed Index

Columns: Date, Classification (Fear/Greed), Value

Download: Fear Greed Index

2. Historical Trader Data from Hyperliquid
Columns: Account, Symbol, Execution Price, Size, Side, Timestamp, Start Position, Event, ClosedPnL, Leverage, etc.

Download: Historical Data

🛠️ Technical Requirements
bash
pip install pandas numpy matplotlib seaborn scikit-learn lightgbm statsmodels scipy
📁 Project Structure
text
├── historical_data.csv          # Trader performance data
├── fear_greed_index.csv         # Market sentiment data
├── assignment_outputs/          # Generated outputs folder
│   ├── daily_aggregates.csv     # Daily aggregated metrics
│   ├── visualizations/          # Analysis charts and plots
│   ├── statistical_results/     # Test results and metrics
│   └── model_outputs/           # Predictive model results
└── analysis_pipeline.py         # Main analysis script
🔧 Analysis Pipeline
The code performs the following comprehensive analysis:

1. Data Loading & Preprocessing
Loads and cleans both datasets

Handles timestamp parsing and data type conversion

Manages missing values and data quality issues

2. Daily Aggregation
Aggregates trader data to daily level metrics:

Total trades and unique accounts

PnL statistics (total, mean, median)

Win rate calculations

Merges with sentiment data

3. Correlation Analysis
Pearson correlation between sentiment and trader performance

Time series visualization of sentiment vs PnL

Scatter plots for relationship exploration

4. Sentiment Bucket Analysis
Categorizes days into Fear (≤40), Neutral (41-59), and Greed (≥60) buckets

Statistical comparison of performance across sentiment categories

Box plots for distribution visualization

5. Advanced Statistical Analysis
Granger Causality Tests: Determines if sentiment predicts future performance

Event Studies: Analyzes large sentiment moves and their impact

Statistical Tests: T-tests and Mann-Whitney U tests for significance

6. Predictive Modeling
LightGBM regression model to predict next-day PnL

Feature engineering with lagged variables

Model evaluation with RMSE and R² metrics

Feature importance analysis

7. Account-Level Analysis
Performance clustering of traders

Identification of top performers

Correlation analysis at individual account level

📈 Key Outputs
The analysis generates:

Visualizations:

Time series charts of sentiment vs performance

Scatter plots and correlation matrices

Box plots by sentiment category

Model prediction vs actual comparisons

Statistical Results:

Correlation coefficients

Granger causality p-values

Statistical test results

Model performance metrics

Data Files:

Daily aggregated datasets

Account performance metrics

Event study results

Model predictions and feature importance
