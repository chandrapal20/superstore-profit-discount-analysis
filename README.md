# Superstore Profit and Discount Analysis (2014-2017)

## Objective
Find out where a retail superstore makes and loses money, and how discounts affect profit, using real sales data.

## Data
Superstore Dataset from Kaggle (by Vivek Chowdhury): 9,994 order lines and 21 columns, covering January 2014 to December 2017. Amounts are in dollars as given in the dataset.

## Tools
Python, Pandas, SQL (SQLite), Matplotlib, Kaggle Notebooks, Claude AI

## Method
1. Checked data quality: 0 missing values and 0 duplicate rows
2. Standardised column names, converted dates and created year, month, shipping days and profit margin columns
3. Answered 8 business questions with SQL queries
4. Built a six-chart dashboard in Matplotlib

## Key Insights
- Total sales about $2.30M, profit about $286K, profit margin 12.5%, across 5,009 orders and 793 customers
- Furniture has $742K in sales but only a 2.5% margin, while Technology (17.4%) and Office Supplies (17.0%) earn much more
- Tables (-$17.7K), Bookcases (-$3.5K) and Supplies (-$1.2K) lose money overall
- About 19% of order lines (1,871) are loss-making
- Margin falls as discount
