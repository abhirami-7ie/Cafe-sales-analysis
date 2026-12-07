# Cafe-sales-analysis

☕ Café Sales Performance Dashboard

An interactive Excel dashboard that explores product performance, payment behaviour and sales patterns across 10,000 café transactions.

📌 Short Description

This project takes café sales data from 2023 with missing, error and unknown entries, cleans it in Excel, and summarises it with pivot tables, pivot charts and slicers.

🛠️ Tech Stack
📗 Microsoft Excel: Data cleaning, analysis and dashboard
🧮 Formulas and lookups: Used to fill in missing values
🔄 Pivot tables and pivot charts: Used to summarise and visualise the data
🎛️ Slicers: Used to filter by item and payment method
📂 Data Source

Source: kaggle

Size: 10,000 transactions from 2023
Products: 8 categories (Cake, Coffee, Cookie, Juice, Salad, Sandwich, Smoothie, Tea)
Workbook sheets: Raw data, cleaned sales table, price reference and inspection sheet
🧹 Data Cleaning
Checked for missing, error and unknown entries
Labelled incomplete categories consistently as "UNKNOWN"
Filled missing unit prices from the price reference where the item was known
Calculated missing quantity (total ÷ price) and missing total (quantity × price)
Created a cleaned date field for time-based analysis
✨ Features and Highlights

Business problem Incomplete sales records make it hard to see which products sell, how customers pay and when demand occurs.

Goal To clean the data and build a single dashboard that answers these questions.

Dashboard includes

* 🔢 KPI cards: Total Revenue, Transactions, Average Order Value, Top Payment Method
* 📈 Revenue by item
* 📊 Item revenue by location (in-store, takeaway, unknown)
* 📅 Weekday demand
* 💳 Revenue by payment method
* 🥧 Top 5 months
* 💡 Key Insights


Overall: Total revenue of 87,593.50, with an average order value of about 8.78

Top items: Salad leads (17,105, about 20% of revenue), followed by Sandwich (13,404) and Smoothie (13,144)

Lowest item: Cookie (3,176)

Payments: Digital Wallet (20,204.50), Credit Card (20,116) and Cash (19,982) are very close 

Weekdays: Demand is fairly even across the week

Data quality: About 31% of revenue has an unknown payment method, so payment findings need caution

🖼️ Dashboard Preview

Café Sales Dashboard

https://github.com/abhirami-7ie/Cafe-sales-analysis/blob/main/cafe_sales_dashboard.png
