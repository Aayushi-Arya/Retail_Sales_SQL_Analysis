# Retail_Sales_SQL_Analysis
This project uses SQL to clean, explore, and analyze retail sales data. It uncovers insights on customer behavior, category performance, and sales trends. The goal is to transform raw data into actionable business intelligence.



## 📂 Project Structure
- **retail_sales.sql** → SQL script to:
  - Create the `retail_sales` table
  - Perform data cleaning
  - Run exploratory and analytical queries
- **SQL - Retail Sales Analysis_utf.csv** → Dataset used for analysis
- **README.md** → Project documentation

---

## 🗄️ Dataset Overview
The dataset includes:
- `transaction_id` → Unique transaction ID  
- `sale_date`, `sale_time` → Date & time of purchase  
- `customer_id`, `gender`, `age` → Customer details  
- `category` → Product category (Clothing, Electronics, Beauty, etc.)  
- `quantity`, `price_per_unit`, `cogs`, `total_sale` → Sales details  

---

## 🔍 SQL Queries Covered
1. Retrieve all sales on a specific date  
2. Filter transactions by category, date, and quantity  
3. Calculate **total sales per category**  
4. Find **average age of Beauty category customers**  
5. Transactions with **sales > 1000**  
6. Sales count by **gender and category**  
7. **Best selling month** per year  
8. **Top 5 customers** by total sales  
9. Unique customer count per category  
10. Orders grouped by **shift (Morning, Afternoon, Evening)**  

---

## 🚀 How to Run
1. Import the dataset (`SQL - Retail Sales Analysis_utf.csv`) into your SQL database.  
2. Run the SQL script (`retail_sales.sql`) in your SQL environment (PostgreSQL/MySQL).  
3. Explore the insights generated from the queries.

---

## 📊 Insights
- Which product categories generate the most sales  
- Customer demographics and buying behavior  
- Best-performing months and top customers  
- Time-of-day sales trends  

---

## 📌 Future Enhancements
- Build a dashboard (Power BI / Tableau / Python) for visualization  
- Add more advanced analytics (e.g., RFM analysis, cohort analysis)  

---

👩‍💻 **Author:** Aayushi Arya  
📅 **Year:** 2025  
