# Sales Data Analysis

A project analyzing sales data from a company that sells model vehicles (cars, motorcycles, planes, trains, etc.) — 2,823 orders across 25 columns covering products, customers, and sales amounts.

## What I did

- Cleaned the dataset: filled missing values in address, state, territory, and postal code columns with "Unknown"
- Explored sales by country, product line, customer, and time
- Combined product line and quarter data to check if a seasonal pattern applied company-wide
- Visualized findings with seaborn and matplotlib

## Questions answered

- Which country made the most sales?
- Which product line made the most sales?
- Which year/month had the most sales?
- Who are the top customers?
- How does each product line perform across quarters?

## Findings

- Classic Cars bring in the most revenue at around 3.84 million
- The USA is the top market by far, with about 3.36 million in sales
- Sales spike every November before dropping right after — this happens every year, tied to holiday shopping season
- This Q4 boost isn't just Classic Cars — every product line sees the same increase, showing it's a company-wide pattern
- Euro Shopping Channel and Mini Gifts Distributors Ltd. are the top two customers by a wide margin, meaning the company relies heavily on them

## Tools

- Python, pandas
- seaborn, matplotlib
- Jupyter Notebook

## Dataset

`sales_data.csv` is included in this repo, originally from [Kaggle](https://www.kaggle.com/datasets/kyanyoga/sample-sales-data).
