# Trader Sentiment Analysis

## Objective
This project analyzes how market sentiment influences trader behavior and performance by combining:
* **Bitcoin Fear & Greed Index** data
* **Historical trader activity** data from Hyperliquid

The goal is to understand whether traders perform differently during various market sentiment conditions: **Extreme Fear, Fear, Neutral, Greed, and Extreme Greed**.

---

## Key Findings

1. **Higher Profitability During Fear**: Average trader profitability was highest during **Extreme Fear** periods. This suggests that high volatility creates stronger entry opportunities for disciplined traders.
2. **Increased Activity During Uncertainty**: Trade frequency increased significantly during fearful market conditions, indicating traders become more active when uncertainty rises.
3. **The Greed Trap**: While average trade sizes were larger during **Greed** periods, profitability was lower. Larger position sizes driven by market euphoria did not improve returns.

---

## Strategy Recommendations

* **During Extreme Fear**: Traders may benefit from increased market participation as volatility appears to create stronger opportunities.
* **During Greed Periods**: Avoid aggressively increasing position sizes; the data shows larger trades during these times did not consistently produce better returns.

---

## Dataset Overview

### 1. Market Sentiment Dataset
* `Date`: Daily timestamp.
* `Sentiment`: Classification (Extreme Fear, Fear, Neutral, Greed, Extreme Greed).

### 2. Historical Trader Dataset
* `Account`: Unique trader ID.
* `Coin`: Asset traded.
* `Trade size`: Volume.
* `Fees`: Transaction costs.
* `Closed PnL`: Realized Profit/Loss.
* `Timestamp`: Trade execution time.

---

## Methodology

* **Data Preparation**: Cleaned missing values and duplicates; standardized timestamps into daily formats.
* **Feature Engineering**: Created daily metrics for Total PnL, Average Trade Size, and Trade Frequency.
* **Data Merge**: Combined datasets on the `Date` column to align sentiment with performance.
* **Analysis**: Compared performance metrics across the five sentiment classes using statistical aggregation.

---

## Project Structure

```text
trader-sentiment-analysis/
│
├── data/
│   ├── raw/           # Original datasets
│   └── processed/     # Cleaned and merged data
│
├── notebooks/
│   └── trader_sentiment_analysis.ipynb
│
├── outputs/           # Visualizations and reports
├── src/               # Processing scripts
├── requirements.txt
└── README.md

How to Run
1. Clone the Repository

git clone [https://github.com/Sumit-342/trader-sentiment-analysis.git](https://github.com/Sumit-342/trader-sentiment-analysis.git)
cd trader-sentiment-analysis
2. Set Up Environment

Windows:


python -m venv venv
venv\Scripts\activate

Mac/Linux:


python -m venv venv
source venv/bin/activate

3. Install Dependencies

pip install -r requirements.txt
4. Run the Analysis

jupyter notebook
Technologies Used
Python: Primary programming language.

Pandas & NumPy: Data manipulation and numerical analysis.

Matplotlib & Seaborn: Data visualization.

Author: Sumit Singh