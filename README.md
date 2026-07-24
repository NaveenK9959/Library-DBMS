# 📚 Library-DBMS

A relational database project for a **Library Management System**, built entirely in SQL. It models how a multi-branch library tracks books, customers, employees, and the issuing/returning of books, and includes a set of analytical queries commonly asked in DBMS coursework and interviews.

## Overview

The system is designed around a small library chain with multiple branches. Each branch has employees, and the library maintains records of registered customers, its book catalog, and every book issue/return transaction. The schema enforces referential integrity through foreign keys so that issues and returns can always be traced back to a valid customer and book.

## Entity-Relationship Design

| Table | Description |
|---|---|
| `Branch` | Library branches, each with a manager, address, and contact number |
| `Employee` | Staff records (name, position, salary), linked to a branch |
| `Customer` | Registered library members and their registration date |
| `Books` | Book catalog with ISBN, title, category, rental price, availability status, author, and publisher |
| `IssueStatus` | Records of books issued to customers, referencing `Customer` and `Books` |
| `ReturnStatus` | Records of books returned, referencing `Books` |

**Relationships:**
- `Employee.branch_no` → `Branch.Branch_no`
- `IssueStatus.Issued_cust` → `Customer.Customer_Id`
- `IssueStatus.Isbn_book` → `Books.ISBN`
- `ReturnStatus.isbn_book2` → `Books.ISBN`

## Repository Contents

| File | Description |
|---|---|
| `LibraryManagementSystem.sql` | Full SQL script — schema creation, sample data inserts, and analytical queries |
| `LibraryDataset.xlsx` | Sample dataset used to populate the tables |
| `README.md` | Project documentation |

## Features

- Multi-branch library schema with employees mapped to branches
- Book catalog with availability tracking (`Status`)
- Issue/return transaction tracking with foreign key integrity
- 10 analytical SQL queries covering joins, aggregation, filtering, and subqueries, including:
  - Listing all currently available books
  - Ranking employees by salary
  - Finding customers who haven't issued any books
  - Counting employees per branch
  - Finding customers who issued books in a given month

## Tech Stack

- **Database:** MySQL
- **Language:** SQL (DDL, DML, and DQL)

## Getting Started

1. Install MySQL (or use a client like MySQL Workbench).
2. Clone the repository:
   ```bash
   git clone https://github.com/NaveenK9959/Library-DBMS.git
   cd Library-DBMS
   ```
3. Run the SQL script:
   ```bash
   mysql -u <username> -p < LibraryManagementSystem.sql
   ```
   Or open `LibraryManagementSystem.sql` in MySQL Workbench and execute it top to bottom.
4. The script will create the `library` database, all six tables, populate them with sample data, and run the analytical queries.

## Sample Queries

```sql
-- Books currently available
SELECT book_title, category, rental_price FROM books WHERE Status = 'Yes';

-- Employees earning above Rs. 50,000
SELECT emp_name, position FROM employee WHERE Salary > 50000;

-- Branches with more than 5 employees
SELECT branch_no, COUNT(emp_id) FROM employee GROUP BY branch_no HAVING COUNT(Emp_id) > 5;
```

## Author

**Naveen Kumar**
- GitHub: [@NaveenK9959](https://github.com/NaveenK9959)
- LinkedIn: [naveen-kumar-934858289](https://linkedin.com/in/naveen-kumar-934858289)
