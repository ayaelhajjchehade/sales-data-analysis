# Sales Data Analysis

**Business question:** Which markets and product lines should this company prioritize, and is the Q4 sales spike limited to one category or a company-wide pattern? This project analyzes sales data from a company that sells model vehicles (cars, motorcycles, planes, trains, etc.) using pandas, matplotlib, and seaborn. The dataset contains 2,823 orders across 25 columns, covering products, customers, and sales amounts.

## Key Insights
- Classic Cars generated the highest revenue at around $3.84 million — the clearest candidate for continued inventory investment.
- The USA is the company's largest market, contributing about $3.36 million in sales.
- Sales consistently peak in November before dropping in the following months, suggesting a strong holiday shopping effect.
- The Q4 increase isn't limited to Classic Cars — every product line experiences the same seasonal boost, indicating a company-wide trend rather than a single-category anomaly.
- Euro Shopping Channel and Mini Gifts Distributors Ltd. are the company's top customers by a wide margin.

## What I Did
- Cleaned the dataset by filling missing values in the address, state, territory, and postal code columns with `"Unknown"`.
- Explored sales by country, product line, customer, and time.
- Combined product line and quarter data to check whether the seasonal pattern applied across the entire company.
- Visualized the findings using matplotlib and seaborn.

## Questions Answered
- Which country generated the most sales?
- Which product line generated the most sales?
- Which year and month had the highest sales?
- Who are the top customers?
- How does each product line perform across different quarters?

## Visualizations

### Sales by Product Line
![Sales by Product Line](images/sales_by_productline.png)
Shows which product lines generated the highest revenue.

### Sales by Country
![Sales by Country](images/sales_by_country.png)
Compares total sales across different countries.

### Monthly Sales Trend
![Monthly Sales Trend](images/monthly_sales.png)
Shows how sales changed over time and highlights the recurring spike in November.

### Top Customers
![Top Customers](images/top_customers.png)
Displays the customers who generated the highest total sales.

### Product Line Performance by Quarter
![Product Line Performance by Quarter](images/productline_quarter.png)
Compares quarterly sales across product lines to identify seasonal patterns.

## Tools
- Python
- pandas
- matplotlib
- seaborn
- Jupyter Notebook

## Dataset
`sales_data.csv` is included in this repository.
Original dataset: [Sample Sales Data on Kaggle](https://www.kaggle.com/datasets/kyanyoga/sample-sales-data)

## Author
Aya — MIS Student, Lebanese University
