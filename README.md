# Market Basket Analysis with Apriori Algorithm

This project applies the Apriori algorithm to a supermarket transaction dataset (`Market_Basket_Optimisation.csv`) to mine frequent itemsets and discover association rules such as "if a customer buys X, they are likely to buy Y".

## Overview

- Loads a market basket dataset with 7,501 transactions and up to 20 items per transaction.
- Converts each row into a list of products (transactions).
- Uses the `apyori` implementation of the Apriori algorithm with:
  - `min_support = 0.003`
  - `min_confidence = 0.2`
  - `min_lift = 3`
  - `min_length = 2`, `max_length = 2`
- Extracts the generated association rules into a clean pandas DataFrame.
- Shows:
  - Left-hand side (LHS) item.
  - Right-hand side (RHS) item.
  - Support, confidence, and lift for each rule.
- Displays the top 10 rules sorted by highest lift.

## Files

- `apriori_market_basket.ipynb` (or `.py`) – code for data preprocessing, Apriori mining, and result formatting.
- `Market_Basket_Optimisation.csv` – transaction dataset.
- `requirements.txt` – Python dependencies.

## Requirements

Install dependencies with:

```bash
pip install -r requirements.txt
