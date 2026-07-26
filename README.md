# Sales Data Analysis

A project analyzing sales data from a company that sells model vehicles (cars, motorcycles, planes, trains, etc.) using **pandas**, **matplotlib**, and **seaborn**. The dataset contains **2,823 orders** across **25 columns**, covering products, customers, and sales amounts.

## What I did

* Cleaned the dataset by filling missing values in the address, state, territory, and postal code columns with `"Unknown"`.
* Explored sales by country, product line, customer, and time.
* Combined product line and quarter data to check whether the seasonal pattern applied across the entire company.
* Visualized the findings using **matplotlib** and **seaborn**.

## Questions Answered

* Which country generated the most sales?
* Which product line generated the most sales?
* Which year and month had the highest sales?
* Who are the top customers?
* How does each product line perform across different quarters?

## Findings

* **Classic Cars** generated the highest revenue at around **$3.84 million**.
* The **USA** is the company's largest market, contributing about **$3.36 million** in sales.
* Sales consistently peak in **November** before dropping in the following months, suggesting a strong holiday shopping effect.
* The Q4 increase isn't limited to Classic Cars—every product line experiences the same seasonal boost, indicating a company-wide trend.
* **Euro Shopping Channel** and **Mini Gifts Distributors Ltd.** are the company's top customers by a wide margin.

## Visualizations

### Sales by Product Line

Shows which product lines generated the highest revenue.

![Sales by Product Line](images/sales_by_productline.png)

---

### Sales by Country

Compares total sales across different countries.

![Sales by Country](images/sales_by_country.png)

---

### Monthly Sales Trend

Shows how sales changed over time and highlights the recurring spike in November.

![Monthly Sales Trend](images/monthly_sales.png)

---

###  Top Customers

Displays the customers who generated the highest total sales.

![Top Customers](images/top_customers.png)

---

### 📈 Product Line Performance by Quarter

Compares quarterly sales across product lines to identify seasonal patterns.

![Product Line Performance by Quarter](images/productline_quarter.png)

## Tools

* Python
* pandas
* matplotlib
* seaborn
* Jupyter Notebook

## Dataset

`sales_data.csv` is included in this repository.

Original dataset: **Sample Sales Data** from Kaggle:

https://www.kaggle.com/datasets/kyanyoga/sample-sales-data
