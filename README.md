Project Overview

This project performs Customer Segmentation using RFM (Recency, Frequency, Monetary) Analysis on retail transaction data.

The goal is to understand customer buying behavior and group customers into different segments so businesses can create targeted marketing strategies and improve sales.

 Objectives

Clean and preprocess raw transaction data

Calculate customer purchase behavior metrics

Segment customers based on value

Visualize segment distribution

Provide business recommendations for each segment

 Dataset Description

The dataset contains online retail transaction records including:

Invoice number

Purchase date

Customer ID

Product quantity

Unit price

Each row represents one transaction.

⚙️ Steps Performed
1. Data Loading

Imported the dataset into pandas for analysis.

2. Data Cleaning

Removed missing customer IDs

Removed cancelled invoices

Removed duplicate records

3. Date Processing

Converted invoice date into proper datetime format.

4. Feature Engineering

Created total purchase amount for each transaction.

5. RFM Calculation

For each customer:

Recency → Days since last purchase

Frequency → Number of orders

Monetary → Total money spent

6. Scoring

Assigned scores from 1 to 5 using quantiles for each RFM metric.

7. Customer Segmentation

Customers grouped into:

Champions

Loyal Customers

New Customers

At Risk

Lost Customers

Potential Customers

8. Visualization

Created a bar chart to show the number of customers in each segment.

9. Export

Saved final segmented customer data into a CSV file.
