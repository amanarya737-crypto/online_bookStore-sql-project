# Online Book Store SQL Project

## Project Overview
This project demonstrates the design and analysis of an Online Book Store database using PostgreSQL.

The project includes:
- Database creation
- CSV data import
- Relationships using foreign keys
- Basic and advanced SQL queries

---

## Technologies Used
- PostgreSQL
- SQL
- pgAdmin
- CSV Dataset

---

## Database Tables
1. Books
2. Customers
3. Orders

---

## SQL Concepts Used
- SELECT
- WHERE
- ORDER BY
- GROUP BY
- HAVING
- JOIN
- LEFT JOIN
- Aggregate Functions
- COALESCE

---

## Sample Query

```sql
SELECT b.genre,
       SUM(o.quantity) AS total_books_sold
FROM books b
JOIN orders o
ON b.book_id = o.book_id
GROUP BY b.genre;
```

---

## Features
- Book sales analysis
- Customer order tracking
- Revenue calculation
- Stock management

---

## Future Improvements
- Window Functions
- Stored Procedures
- Power BI Dashboard