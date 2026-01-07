Online Bookstore Database (SQL Practice Project)

Overview
This project is a SQL practice assignment for designing and querying an Online Bookstore database.
It focuses on table creation, data insertion, and writing common SQL queries using PostgreSQL.

The database includes customers, books, and orders with proper data types, constraints, and relationships.

Database Schema

Table 1: customers
Stores customer information.

Columns
customer_id INTEGER PRIMARY KEY
first_name VARCHAR(50)
last_name VARCHAR(50)
email VARCHAR(100)
city VARCHAR(50)
country VARCHAR(50)
registration_date DATE

Table 2: books
Stores book catalog information.

Columns
book_id INTEGER PRIMARY KEY
title VARCHAR(200)
author VARCHAR(100)
genre VARCHAR(50)
price DECIMAL(10,2)
publication_year INTEGER
stock_quantity INTEGER

Table 3: orders
Stores order transaction details.

Columns
order_id INTEGER PRIMARY KEY
customer_id INTEGER (Foreign Key → customers.customer_id)
book_id INTEGER (Foreign Key → books.book_id)
order_date DATE
quantity INTEGER
total_amount DECIMAL(10,2)

Dataset

customers table
10 records containing customer names, emails, locations, and registration dates.

books table
14 records containing book titles, authors, genres, prices, publication years, and stock quantities.

orders table
18 records linking customers and books with order dates, quantities, and total amounts.

Practice Questions Covered

• Display all books ordered by price (lowest to highest)
• Find distinct countries of customers
• Find books whose titles start with "The"
• Rename first_name column to customer_first_name
• Filter books by genre
• Count total orders
• Calculate average book price by genre with conditions
• Filter customers by email and country
• Format customer names and city fields
• Aggregate revenue and order statistics for June 2023

Technology Used

• PostgreSQL
• Beekeeper Studio (SQL client)
• Git & GitHub

How to Run

Create the tables using the provided SQL schema file

Insert data using the insert statements

Run the practice queries in Beekeeper Studio or psql

Purpose

This project is intended for learning and practicing SQL fundamentals including table design, constraints, joins, aggregation, filtering, and formatting.
