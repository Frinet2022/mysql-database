MySQL Database Queries Repository

📋 Project Overview
This repository contains a collection of SQL queries for a typical business database system. The queries demonstrate common database operations including data retrieval, filtering, sorting, and limiting results.

🗂️ Database Schema
The queries are designed for a standard business database with the following main tables:
- `payments` - Customer payment records
- `orders` - Customer order information
- `employees` - Employee details and contact information
- `offices` - Office location data
- `products` - Product inventory and pricing

📊 SQL Queries Included

1. Payment Information Retrieval
```sql
SELECT checkNumber, paymentDate, amount FROM payments;
