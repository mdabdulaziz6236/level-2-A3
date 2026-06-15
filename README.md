# Football Ticket Booking System - Database Project ⚽🎟️

## 📌 Project Overview
This repository contains the complete database setup, schema design, and SQL queries for a **Football Ticket Booking System**. The project demonstrates the creation of relational tables, implementation of various constraints, data seeding, and writing complex SQL queries.

## 🛠️ What Has Been Done in `QUERY.sql`?


### 1. Database Schema & Table Creation
Here, three relational tables are created with appropriate data types (`INT`, `VARCHAR`) and strict database constraints to ensure data integrity:
* **Users Table:**
  * `user_id` as Primary Key.
  * `email` is set to `UNIQUE` to prevent duplicates.
  * `CHECK` constraint on `role` to allow only 'Ticket Manager' or 'Football Fan'.
* **Matches Table:**
  * `match_id` as Primary Key.
  * `CHECK` constraint ensures `base_ticket_price` is not negative.
  * `CHECK` constraint restricts `match_status` to specific predefined values.
* **Bookings Table:**
  * `booking_id` as Primary Key.
  * `user_id` and `match_id` as **Foreign Keys** referencing Users and Matches tables (with `ON DELETE CASCADE`).
  * `CHECK` constraints applied to `payment_status` and `total_cost`.

### 2. Data Seeding 
To test the queries, sample mock data has been inserted into all three tables:
* **4 Users** (including one with a NULL phone number).
* **5 Matches** (with different statuses and base prices).
* **5 Bookings** (linking users and matches, including a booking with NULL payment status).

### 3. Complex SQL Queries
The script includes 7 queries solving specific real-world business scenarios using advanced SQL concepts:
* **Query 1:** Filtering data using multiple `WHERE` conditions (Champions League matches that are 'Available').
* **Query 2:** Pattern matching using `LIKE` and `ILIKE` (Case-insensitive search for names).
* **Query 3:** Handling missing values using `IS NULL` and replacing them dynamically with `COALESCE`.
* **Query 4:** Combining data from three different tables using multiple `INNER JOIN` operations.
* **Query 5:** Using `LEFT JOIN` to retrieve all users, including those who have never made a booking.
* **Query 6:** Implementing a **Subquery** and an Aggregate function (`AVG`) inside the `WHERE` clause.
* **Query 7:** Using `ORDER BY` with `LIMIT` and `OFFSET` for pagination (Skipping the top row and showing the next two).

---
## 🚀 How to Use
1. Clone this repository.
2. Open `QUERY.sql` in any database management tool (e.g., pgAdmin, DBeaver, or VS Code with SQL extensions).
3. Run the script in a PostgreSQL or MySQL environment. *(Note: If using MySQL, change `ILIKE` to `LIKE` in Query 2).*

---
*Developed as part of a database evaluation assignment.*