# Week-3-Database-and-SQL-Workbook-3

# 🗄️ Databases & MySQL | Data Technician Bootcamp – Week 3

## Overview

Week 3 was where data started to feel less like rows in a spreadsheet and more like a connected ecosystem.

This module focused on understanding how organisations store, structure, manage, and retrieve information using relational databases and SQL. Working with the Northwind database, I learned how data professionals move beyond Excel and begin querying thousands of records efficiently through structured database systems.

Alongside writing SQL queries, I explored database design, normalisation, relationships, primary and foreign keys, relational vs non-relational databases, and the logic behind combining data from multiple tables to answer real business questions.

---

# 🏗️ Database Design & Data Modelling

Before writing queries, I developed an understanding of how databases are structured behind the scenes.

### Concepts Explored

* Relational Database Management Systems (RDBMS)
* Database Normalisation
* Primary Keys (PK)
* Foreign Keys (FK)
* One-to-One Relationships
* One-to-Many Relationships
* Many-to-Many Relationships
* Relational vs NoSQL Databases
* Data Integrity & Reducing Duplication

### Practical Activity

Using a fictional training provider (SkillUp Academy), I designed a normalised database structure containing:

| Table      | Purpose                    |
| ---------- | -------------------------- |
| Students   | Stores learner information |
| Courses    | Stores course information  |
| Tutors     | Stores trainer details     |
| Enrolments | Links students to courses  |

This exercise helped me understand how organisations reduce duplicated data and improve reporting by creating relationships between tables rather than storing everything in a single spreadsheet.

---

# 🔍 SQL Querying Fundamentals

Using MySQL Workbench and the Northwind database, I learned how SQL allows analysts to retrieve exactly the information required rather than manually searching through datasets.

## Retrieving Data

```sql
SELECT * 
FROM Customers;
```

### Why I Used It

Returns every column and every row from a table.

### What It Means

Essentially asking the database:

> "Show me everything you know about every customer."

---

## Selecting Specific Columns

```sql
SELECT CustomerName, City
FROM Customers;
```

### Why I Used It

When only certain information is required for analysis or reporting.

### What It Means

Instead of bringing back unnecessary data, the query retrieves only the fields needed.

This improves readability and efficiency.

---

## Removing Duplicates

```sql
SELECT DISTINCT City
FROM Customers;
```

### Why I Used It

To identify unique customer locations.

### What It Means

If 50 customers live in London, London only appears once.

Useful for:

* Market expansion
* Delivery planning
* Regional reporting

---

# 🎯 Filtering Data with WHERE

One of the most useful skills I developed was filtering datasets to answer specific business questions.

## Example: High Value Products

```sql
SELECT *
FROM Products
WHERE Price > 50;
```

### Why I Used It

To identify premium products within the inventory.

### What It Means

The database only returns products whose value exceeds £50.

Think of it as applying a filter in Excel, but directly at database level.

---

## Example: Multiple Conditions

```sql
SELECT *
FROM Customers
WHERE Country IN ('USA','UK');
```

### Why I Used It

To identify customers located in specific countries.

### Skills Developed

* WHERE
* IN
* AND
* OR

These operators allow analysts to create highly targeted queries for reporting and segmentation.

---

# 📊 Sorting & Organising Results

## Example

```sql
SELECT *
FROM Orders
ORDER BY OrderDate DESC;
```

### Why I Used It

To review the most recent orders first.

### What It Means

The database sorts results from newest to oldest rather than returning them randomly.

### Skills Developed

* ORDER BY
* ASC (Ascending)
* DESC (Descending)

---

# 🔗 SQL JOINs – Connecting the Dots

This was probably the most rewarding part of the workbook.

JOINs transformed separate tables into meaningful business information.

Without JOINs, databases are simply collections of isolated tables.

With JOINs, they become stories.

---

## Example: Products & Suppliers

```sql
SELECT
    Products.ProductName,
    Suppliers.CompanyName AS SupplierName
FROM Products
JOIN Suppliers
ON Products.SupplierID = Suppliers.SupplierID;
```

### Why I Used It

To identify which supplier provides each product.

### What It Means

The database links matching SupplierID values between two tables and combines the information.

Instead of:

| Product |
| ------- |
| Chai    |

and

| Supplier       |
| -------------- |
| Exotic Liquids |

being separate...

The query creates:

| Product | Supplier       |
| ------- | -------------- |
| Chai    | Exotic Liquids |

---

## JOIN Types Learned

### INNER JOIN

Returns records that exist in both tables.

**Best for:** Finding matching records only.

---

### LEFT JOIN

Returns everything from the left table plus matching records from the right.

**Best for:** Finding missing relationships.

---

### RIGHT JOIN

Returns everything from the right table plus matching records from the left.

**Best for:** Auditing completeness of data.

---

### FULL OUTER JOIN

Returns everything from both tables, even where no match exists.

**Best for:** Data reconciliation.

---

### CROSS JOIN

Returns every possible combination.

**Best for:** Scenario planning and modelling.

---

# 📈 Grouping & Aggregation

I also explored how SQL can summarise large datasets.

## Example Concepts

```sql
COUNT()
SUM()
AVG()
GROUP BY
```

### Why These Matter

Rather than viewing thousands of individual rows, aggregation allows analysts to answer questions such as:

* How many customers do we have?
* What is the average product price?
* Which category sells the most products?
* How many orders exist per country?

This is where SQL begins moving from data retrieval into analytical insight generation.

---

# 🌐 Relational vs NoSQL Thinking

A key takeaway from this week was understanding that not all data belongs in the same type of database.

### Relational Databases

Best for:

* Structured information
* Customer records
* Orders
* Products
* Financial transactions

### NoSQL Databases

Best for:

* Website activity logs
* User behaviour tracking
* Documents
* Feedback comments
* Flexible data structures

Understanding when to use each approach is just as important as learning SQL itself.

---

# 🛠 Technologies Used

### MySQL Workbench

Database querying and exploration.

### SQL

Data retrieval, filtering, sorting, joining and aggregation.

### Northwind Database

Used for real-world business query scenarios.

### Database Modelling

Designing relational database structures and relationships.

---

# Key Skills Developed

✅ Database Fundamentals

✅ Relational Database Design

✅ Data Normalisation

✅ Primary & Foreign Keys

✅ SQL Query Writing

✅ Data Filtering

✅ Data Sorting

✅ DISTINCT Queries

✅ JOIN Operations

✅ Data Aggregation

✅ Problem Solving with SQL

✅ Translating Business Questions into Queries

---

## Reflection

This week changed the way I think about data.

Before learning SQL, finding information often meant scrolling through spreadsheets and manually filtering rows. Working with databases showed me how analysts can ask precise questions and retrieve meaningful answers in seconds.

One thing I particularly enjoyed was seeing how separate tables could be connected through JOINs. It reinforced an important lesson:

> Data is rarely valuable in isolation — the real insight comes from understanding how different pieces connect together.

Week 3 strengthened my foundation in database technologies and gave me my first practical experience writing queries that mirror the types of requests analysts solve every day in real organisations.
