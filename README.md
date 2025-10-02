 Task 7 - SQL + Python Sales Analysis

## 🎯 Objective
The goal of this task is to perform **sales analysis** using a combination of SQL (for querying data) and Python (for visualization & reporting).  
We created a small SQLite database of sales transactions, queried product-level summaries, and visualized the results.

---

## 🛠️ Tools Used
- **Google Colab / VS Code / Jupyter Notebook**  
- **SQLite (via Python `sqlite3` library)**  
- **pandas** → For running SQL queries & saving CSV outputs  
- **matplotlib** → For creating bar chart visualizations  

---

## 📂 Dataset
We created a synthetic **sales dataset** with fields:
- `id` → Transaction ID  
- `product` → Product name (e.g., Phone, Laptop)  
- `quantity` → Units sold  
- `price` → Unit price  
- `sale_date` → Transaction date  

---

## 📊 SQL Queries Implemented
1. **Sales Summary by Product**  
```sql
SELECT product,
       SUM(quantity) AS total_qty,
       SUM(quantity * price) AS revenue
FROM sales
GROUP BY product
ORDER BY revenue DESC;
