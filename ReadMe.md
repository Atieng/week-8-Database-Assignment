## Library Management System Database
A complete MySQL database for managing library operations including books, members, borrowing, and fines.

### 🚀 Quick Start
sql
-- Create and use database
mysql -u root -p < library_management_system.sql

### 📊 Core Features
- Member Management - Track patrons and membership types
- Book Catalog - Manage books, authors, and copies
- Borrowing System - Handle loans, returns, and renewals
- Reservations - Book holding system
- Fines Management - Late returns and damage tracking
- Multi-Branch Support - Manage multiple library locations

### 🗃️ Main Tables
- Members - Library patrons
- Books - Book catalog
- Authors - Writer information
- Book_Copies - Individual copies
- Borrowing_Records - Loan history
- Fines - Penalty tracking
- Reservations - Hold system
- Library_Branches - Location management

### 🔗 Key Relationships
- One-to-Many: Publishers→Books, Categories→Books
- Many-to-Many: Books↔Authors, Members↔Books
- One-to-One: Borrowing_Records→Fines

### 💡 Example Queries
Available Books:
 
"" SELECT title, author_name 
FROM Books 
WHERE copy_status = 'Available';
Member Fines:""


"" SELECT member_name, SUM(fine_amount) 
FROM Fines 
WHERE status = 'Unpaid';""

### 📋 Constraints
- Primary & Foreign Keys
- Unique constraints (email, ISBN)
- NOT NULL for required fields
- sENUM types for status values

