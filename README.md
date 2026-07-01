# Market Sentiment and Hyperliquid Trader Performance Analysis

## Project Overview

This project analyzes Hyperliquid trading history together with the Bitcoin Fear & Greed Index to understand how market sentiment relates to trader profitability, trading activity, fees, coin performance, and account-level performance.

The main deliverable is a professional Jupyter Notebook, `notebook.ipynb`, designed for an AI internship data analysis assignment.

## Dataset Description

### `historical_data.csv`

Hyperliquid trading history containing fields such as:

- Account
- Coin
- Execution Price
- Size Tokens
- Size USD
- Side
- Direction
- Closed PnL
- Fee
- Timestamp IST
- Timestamp

### `fear_greed_index.csv`

Bitcoin market sentiment data containing:

- timestamp
- value
- classification
- date

The notebook creates a shared `Date` column and merges both datasets so each trade can be analyzed against the corresponding daily market sentiment.

## Technologies Used

- Python
- pandas
- numpy
- matplotlib
- seaborn
- Jupyter Notebook

## Project Structure

```text
AI-Internship-Assignemment/
|-- notebook.ipynb
|-- README.md
|-- requirements.txt
```

The notebook can read the CSV files from the project folder, a `data/` subfolder, the parent folder, or the user's Downloads folder.

## How to Run the Notebook

1. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

2. Make sure the datasets are available as:

   ```text
   historical_data.csv
   fear_greed_index.csv
   ```

3. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open `notebook.ipynb` and run the cells from top to bottom.

## Key Insights

The notebook is designed to answer the following questions:

- How does Bitcoin market sentiment affect trader profitability?
- Which sentiment classification produced the highest average Closed PnL?
- Which sentiment classification produced the largest total losses?
- Which coins were traded most frequently?
- Which coins generated the highest total Closed PnL?
- Which trader accounts performed best?
- How do fees, trade direction, and trade side relate to profitability?
- What trends appear in daily and monthly trading activity?

## Future Improvements

- Add win-rate and loss-rate analysis by sentiment.
- Include risk-adjusted performance metrics.
- Study position size and leverage effects.
- Analyze trader consistency over time.
- Compare results across different market volatility regimes.
- Build an interactive dashboard for filtering by account, coin, and sentiment.
