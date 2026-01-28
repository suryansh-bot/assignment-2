# E-Commerce Sales Analysis Report

This project analyzes transaction data from `orders.json` to extract key business insights regarding customer behavior, revenue distribution, and payment preferences. The analysis is performed using Python (Pandas/NumPy) in `assignment2.ipynb`.

## 📊 Executive Summary of Findings

The following insights were derived from the dataset processed in this assignment:

* **Top Revenue Location**: **Delhi** is the highest revenue-generating city (₹68,000), followed by Mumbai (₹32,000) and Chennai (₹18,000).
* **Best-Performing Category**: The **Electronics** category generated the highest total revenue.
* **Customer Leader**: **Rahul Sharma** is the top customer by revenue, contributing **₹56,000** to total sales.
* **Payment Preferences**: **UPI** is the most preferred payment method among successful transactions.
* **Order Economics**:
    * **Average Order Value (AOV)**: ₹24,600 per successful order.
    * **High-Value Transactions**: There were **2** "High Value" orders (exceeding ₹30,000).
* **Transaction Health**: The dataset contains 6 orders in total: 5 **Success** and 1 **Failed**.

## 📂 File Contents

### 1. `orders.json` (Data Source)
Contains nested hierarchical data for 6 transactions with the following fields:
* **Customer Details**: ID, Name, City.
* **Items**: List of products, categories, prices, and quantities.
* **Payment**: Method (Credit Card, UPI, Cash, etc.) and Status (Success/Failed).

### 2. `assignment2.ipynb` (Analysis Logic)
A Jupyter Notebook that performs the following data transformations:
* **Flattening**: Converts the nested JSON into a structured Pandas DataFrame.
* **Revenue Calculation**: Computes `Total Amount = Price * Quantity`.
* **Data Cleaning**: 
    * Filters out failed transactions (e.g., The order from *Pune* / *Amit Patel* marked as "Failed" is set to ₹0 revenue).
    * Dates converted to standard DateTime format.
* **Flagging**: Adds a "High Value Order Flag" for cart totals > 30,000.

## 🛠 Usage
To reproduce these findings:
1.  Ensure `orders.json` is in the working directory.
2.  Run `assignment2.ipynb` using a Jupyter environment.
3.  The notebook will output the specific tables and summary statistics cited above.
