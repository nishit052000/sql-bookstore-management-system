SQL Bookstore Management System
Project Overview

This project is a relational database system built using SQL to manage bookstore operations. It stores and analyzes information related to books, customers, and orders. The project demonstrates practical SQL skills such as database creation, data import, joins, aggregations, and business analysis queries.

Features
Manage book inventory with stock and pricing details
Store customer information
Track customer orders and sales transactions
Generate revenue reports
Analyze customer purchasing behavior
Monitor remaining stock after orders
Identify bestselling books and top customers


Database Schema

Tables Used
Books
Book_ID
Title
Author
Genre
Published_Year
Price
Stock

Customers

Customer_ID
Name
Email
Phone
City
Country

Orders

Order_ID
Customer_ID
Book_ID
Order_Date
Quantity
Total_Amount

Technologies Used

SQL
PostgreSQL / MySQL (update based on what you used)
CSV Data Import

SQL Concepts Applied

CREATE TABLE
PRIMARY KEY / FOREIGN KEY
SELECT Queries
WHERE Conditions
ORDER BY
GROUP BY
HAVING
Aggregate Functions (SUM, AVG, COUNT)
INNER JOIN / LEFT JOIN
Data Analysis Queries

Sample Business Insights

Total revenue generated from all orders
Most frequently ordered book
Top spending customer
Total books sold by genre
Remaining stock after sales
Customers with multiple orders
Most expensive books by genre
