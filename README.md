# 🗄️ Relational Database & Customer Retention Performance Audit (SQL)

## 📌 Project Background & Context

* **Role:** Associate Data Analyst (Data Analysis Bootcamp Client Project)
* **Stakeholder Audience:** Head of Operations & Product Strategy Team
* **Context:** As part of my intensive Data Technician Bootcamp, I took on the role of a data consultant to complete a hands-on performance audit for a global e-commerce enterprise specializing in popular consumer electronics. Moving beyond basic spreadsheet management, this project required using advanced SQL architectures to analyze a relational database of over 100,000 transactional and demographic records across key international markets to identify customer retention trends and optimize reporting efficiency.

---

## 📑 Executive Summary

An analysis of global sales transactions reveals that North America and EMEA stand as the primary revenue engines, dominating volume and driving 80% of total sales. Product-wise, monitors and airpods represent the highest-converting categories, pulling in 60% of all product revenue. Conversely, a severe customer retention deficit was identified across the entire platform, underperforming expectations due to a steady decline in unique and repeat purchase rates over the last three fiscal periods.

Through this analysis, I delivered optimized SQL reporting scripts designed to help teams stabilize customer lifetime value (CLV) and investigate engagement drops within underperforming digital loyalty channels.

---

## 🛠️ Technical Workflow & Practical Applications

During my bootcamp training, I applied industry-standard SQL workflows to clean, model, and visualize real-world business data:

### 1. Data Hygiene & Engineering

* **Transaction Integrity:** Implemented explicit `INNER JOIN` and `LEFT JOIN` schema constraints to ensure zero data loss or row duplication when linking transactional fact tables to customer profile tables.
* **Database Lookups:** Utilized primary and foreign key mapping to securely handle messy data, successfully identifying orphan data points (unmatched customer IDs) and safely grouping them as "Guest Checkouts" to maintain a clean relational dataset.

### 2. Automated Business Logic

To simulate a real reporting environment, I built conditional logical frameworks directly into the query scripts to automate how customer order frequency is classified:

* **High Frequency:** Order Count > 10 purchases
* **Medium Frequency:** Order Count 5–10 purchases
* **Low Frequency:** Order Count < 5 purchases

**Query Architecture Applied:**
```sql
SELECT 
    customer_id,
    COUNT(order_id) AS total_orders,
    CASE 
        WHEN COUNT(order_id) > 10 THEN 'High Frequency'
        WHEN COUNT(order_id) >= 5 THEN 'Medium Frequency'
        ELSE 'Low Frequency'
    END AS customer_velocity_tier
FROM sales_transactions
GROUP BY customer_id;
