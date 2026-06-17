# 📚 Smart Library Management System — Use Case & Database Schema

This document provides a detailed analysis of the system architecture, use cases, and database schema, extracted from the actual codebase of the project.

---

## 1. Actors Overview

| Actor | Description | Role in System |
|-------|-------------|----------------|
| **Admin** | System administrator with full permissions, including system configuration and account provisioning. | `role = 'admin'` |
| **Librarian / Staff** | Library operator. Responsible for managing books, readers, and borrowing/returning transactions. | `role = 'librarian'` or `'staff'` |
| **System** | Background automation agent. Responsible for automated tasks such as overdue flag updates, penalty calculations, and book availability synchronization. | Automated |

---

## 2. Use Case Diagram — Overview (8 Consolidated Use Cases)

We have modeled the system's requirements into **8 consolidated Use Cases**, each containing its own separate diagram and detailed documentation file:

| Use Case | Detailed Specification (.md) | Detailed Diagram (.drawio) |
|----------|------------------------------|----------------------------|
| **UC01: Login & Account Management** | [uc01_login_account_management.md](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/use_cases/uc01_login_account_management.md) | [uc01_login_account_management.drawio](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/uc01_login_account_management.drawio) |
| **UC02: Book Management** | [uc02_book_management.md](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/use_cases/uc02_book_management.md) | [uc02_book_management.drawio](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/uc02_book_management.drawio) |
| **UC03: Reader Management** | [uc03_reader_management.md](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/use_cases/uc03_reader_management.md) | [uc03_reader_management.drawio](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/uc03_reader_management.drawio) |
| **UC04: Book Borrowing** | [uc04_book_borrowing.md](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/use_cases/uc04_book_borrowing.md) | [uc04_book_borrowing.drawio](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/uc04_book_borrowing.drawio) |
| **UC05: Book Return & Extension** | [uc05_book_return_extension.md](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/use_cases/uc05_book_return_extension.md) | [uc05_book_return_extension.drawio](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/uc05_book_return_extension.drawio) |
| **UC06: Category Management** | [uc06_category_management.md](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/use_cases/uc06_category_management.md) | [uc06_category_management.drawio](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/uc06_category_management.drawio) |
| **UC07: Reports & Statistics** | [uc07_reports_statistics.md](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/use_cases/uc07_reports_statistics.md) | [uc07_reports_statistics.drawio](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/uc07_reports_statistics.drawio) |
| **UC08: System Configuration** | [uc08_system_configuration.md](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/use_cases/uc08_system_configuration.md) | [uc08_system_configuration.drawio](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/uc08_system_configuration.drawio) |

---

### Global Use Case Diagram Overview

Below is the consolidated system-wide Use Case Diagram:

```mermaid
graph TB
    subgraph Actors
        Admin["👤 Admin"]
        Librarian["👤 Librarian / Staff"]
        System["⚙️ System"]
    end

    subgraph UC_Auth["🔐 Authentication"]
        UC1["UC01: Login & Account Management"]
    end

    subgraph UC_Book["📖 Book Management"]
        UC2["UC02: Book Management"]
    end

    subgraph UC_Reader["👥 Reader Management"]
        UC3["UC03: Reader Management"]
    end

    subgraph UC_Borrow["🔄 Borrow & Return"]
        UC4["UC04: Book Borrowing"]
        UC5["UC05: Book Return & Extension"]
    end

    subgraph UC_Category["📂 Category Management"]
        UC6["UC06: Category Management"]
    end

    subgraph UC_Report["📊 Reports & Stats"]
        UC7["UC07: Reports & Statistics"]
    end

    subgraph UC_Settings["⚙️ System Configuration"]
        UC8["UC08: System Configuration"]
    end

    %% Admin permissions (all access)
    Admin --> UC1
    Admin --> UC2
    Admin --> UC3
    Admin --> UC4
    Admin --> UC5
    Admin --> UC6
    Admin --> UC7
    Admin --> UC8

    %% Librarian / Staff permissions (no UC08 System Configuration)
    Librarian --> UC1
    Librarian --> UC2
    Librarian --> UC3
    Librarian --> UC4
    Librarian --> UC5
    Librarian --> UC6
    Librarian --> UC7

    %% System Actor - background tasks supporting UC04, UC05
    System -.->|auto-update overdue| UC5
    System -.->|auto-update availability| UC4
```

---

## 3. Detailed Use Cases

*(Detailed specifications and flowcharts can be found in their respective files linked above.)*

---

### UC01: Login & Account Management
* **Detailed specification file:** [uc01_login_account_management.md](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/use_cases/uc01_login_account_management.md)
* **Detailed draw.io diagram:** [uc01_login_account_management.drawio](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/uc01_login_account_management.drawio)

| Attribute | Details |
|-----------|---------|
| **Use Case ID** | UC01 |
| **Name** | Login & Account Management |
| **Actor** | Admin, Librarian, Staff |
| **Description** | Users log in to the system using their email and password to access their profile. The Admin can also provision new staff accounts. |
| **Pre-conditions** | The user account must exist in the database (except when an Admin is creating a new staff account). |
| **Post-conditions** | The user is issued a JWT token (valid for 7 days) and redirected to the Dashboard. |

---

### UC02: Book Management
* **Detailed specification file:** [uc02_book_management.md](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/use_cases/uc02_book_management.md)
* **Detailed draw.io diagram:** [uc02_book_management.drawio](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/uc02_book_management.drawio)

| Attribute | Details |
|-----------|---------|
| **Use Case ID** | UC02 |
| **Name** | Book Management |
| **Actor** | Admin, Librarian, Staff |
| **Description** | Allows searching, viewing, adding, updating, and deleting books in the library. Supports filtering by genre/category, availability status, and sorting. |
| **Pre-conditions** | User is logged in with a valid JWT token. |
| **Post-conditions** | Book data is updated in the `books` table. |

---

### UC03: Reader Management
* **Detailed specification file:** [uc03_reader_management.md](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/use_cases/uc03_reader_management.md)
* **Detailed draw.io diagram:** [uc03_reader_management.drawio](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/uc03_reader_management.drawio)

| Attribute | Details |
|-----------|---------|
| **Use Case ID** | UC03 |
| **Name** | Reader Management |
| **Actor** | Admin, Librarian, Staff |
| **Description** | Allows registration, profile updates, deletion of reader cards, and checking reader borrowing statistics. |
| **Pre-conditions** | User is logged in. |
| **Post-conditions** | Reader records are updated in the `readers` table. |

---

### UC04: Book Borrowing
* **Detailed specification file:** [uc04_book_borrowing.md](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/use_cases/uc04_book_borrowing.md)
* **Detailed draw.io diagram:** [uc04_book_borrowing.drawio](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/uc04_book_borrowing.drawio)

| Attribute | Details |
|-----------|---------|
| **Use Case ID** | UC04 |
| **Name** | Book Borrowing (Issue Book) |
| **Actor** | Admin, Librarian, Staff |
| **Description** | Registers a new book borrow transaction. Enforces business rules (membership check, borrowing quota limit, and book availability) under SQL transaction isolation. |
| **Pre-conditions** | Reader card is `active`, book `available > 0`, and reader active loans < `max_borrow`. |
| **Post-conditions** | A borrow record is added with status `'borrowed'`, and `books.available` is decremented by 1. |

---

### UC05: Book Return & Extension
* **Detailed specification file:** [uc05_book_return_extension.md](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/use_cases/uc05_book_return_extension.md)
* **Detailed draw.io diagram:** [uc05_book_return_extension.drawio](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/uc05_book_return_extension.drawio)

| Attribute | Details |
|-----------|---------|
| **Use Case ID** | UC05 |
| **Name** | Book Return & Extension |
| **Actor** | Admin, Librarian, Staff; **System** (overdue agent) |
| **Description** | Handles returning a borrowed book (and applying late fees if overdue), extending a due date, and viewing overdue loan lists. |
| **Pre-conditions** | An active borrow record exists with status `'borrowed'` or `'overdue'`. |
| **Post-conditions** | On Return: status changes to `'returned'`, `books.available` increments by 1. On Extension: `due_date` is updated. |

---

### UC06: Category Management
* **Detailed specification file:** [uc06_category_management.md](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/use_cases/uc06_category_management.md)
* **Detailed draw.io diagram:** [uc06_category_management.drawio](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/uc06_category_management.drawio)

| Attribute | Details |
|-----------|---------|
| **Use Case ID** | UC06 |
| **Name** | Category Management |
| **Actor** | Admin, Librarian, Staff |
| **Description** | Allows library staff to define, update, and manage book categories (Genre Indexes) to organize resources. |
| **Pre-conditions** | User is logged in. |

---

### UC07: Reports & Statistics
* **Detailed specification file:** [uc07_reports_statistics.md](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/use_cases/uc07_reports_statistics.md)
* **Detailed draw.io diagram:** [uc07_reports_statistics.drawio](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/uc07_reports_statistics.drawio)

| Attribute | Details |
|-----------|---------|
| **Use Case ID** | UC07 |
| **Name** | Reports & Statistics |
| **Actor** | Admin, Librarian, Staff |
| **Description** | Renders analytical charts, metrics, and list aggregates showing circulation volume, overdue status, genre trends, and allows exporting reports. |
| **Pre-conditions** | User is logged in. |

---

### UC08: System Configuration
* **Detailed specification file:** [uc08_system_configuration.md](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/use_cases/uc08_system_configuration.md)
* **Detailed draw.io diagram:** [uc08_system_configuration.drawio](file:///c:/Users/legion/.gemini/antigravity-ide/scratch/smart-library-management-system/docs/uc08_system_configuration.drawio)

| Attribute | Details |
|-----------|---------|
| **Use Case ID** | UC08 |
| **Name** | System Configuration |
| **Actor** | **Admin only** (Librarian/Staff can view, but write actions are blocked) |
| **Description** | Sets global settings for borrowing times, fine multipliers, automatic reminders, and manages staff account provisioning. |
| **Pre-conditions** | Logged-in user role is `'admin'`. |

---

## 4. Use Case Actor Matrix

| UC ID | Use Case | Admin | Librarian / Staff | System |
|-------|----------|:-----:|:-----------------:|:------:|
| **UC01** | Login & Account Management | ✅ *(includes provisioning)* | ✅ | |
| **UC02** | Book Management | ✅ | ✅ | |
| **UC03** | Reader Management | ✅ | ✅ | |
| **UC04** | Book Borrowing | ✅ | ✅ | ✅ *(auto-adjust inventory)* |
| **UC05** | Book Return & Extension | ✅ | ✅ | ✅ *(calculate penalty & overdue)* |
| **UC06** | Category Management | ✅ | ✅ | |
| **UC07** | Reports & Statistics | ✅ | ✅ | |
| **UC08** | System Configuration | ✅ | ❌ *(view-only)* | |

---

## 5. Use Case Consolidation Mapping

This table outlines how the original 36 use cases were consolidated into 8 main use cases:

| Consolidated UC | Encompassed Original Use Cases |
|-----------------|--------------------------------|
| **UC01** | Login, Staff Provisioning, View profile, Log out. |
| **UC02** | View book list, Search books, Filter/sort, Add/Edit/Delete book records. |
| **UC03** | View reader list, Add/Edit/Delete reader profile, View reader borrowing statistics. |
| **UC04** | Issue books, Check inventory availability, Validate reader quota. |
| **UC05** | Return book, Compute late penalty, Extend due date, List overdue books, Get borrower history. |
| **UC06** | Add, Edit, Delete Category Index. |
| **UC07** | Dashboard statistics, Circulation trend bar chart, Genre pie chart, Export reports (PDF/Excel). |
| **UC08** | Modify library limits (fine rate, borrow limit, borrowing days), Toggle notifications, Reset settings. |

---

## 6. Database Schema

### 6.1 ER Diagram (Entity Relationship)

```mermaid
erDiagram
    USERS {
        int id PK "AUTO_INCREMENT"
        varchar name "NOT NULL"
        varchar email "UNIQUE, NOT NULL"
        varchar password "NOT NULL (bcrypt hash)"
        enum role "admin | librarian | staff"
        varchar avatar_url "NULL"
        datetime created_at "DEFAULT CURRENT_TIMESTAMP"
    }

    BOOKS {
        int id PK "AUTO_INCREMENT"
        varchar book_code "UNIQUE (BK-XXX)"
        varchar title "NOT NULL"
        varchar author "NOT NULL"
        varchar isbn "NULL"
        varchar category "DEFAULT General"
        varchar publisher "NULL"
        int publish_year "NULL"
        int quantity "DEFAULT 1"
        int available "DEFAULT 1"
        varchar cover_url "NULL"
        text description "NULL"
        enum status "available | borrowed | lost"
        datetime created_at "DEFAULT CURRENT_TIMESTAMP"
        datetime updated_at "ON UPDATE"
    }

    READERS {
        int id PK "AUTO_INCREMENT"
        varchar reader_code "UNIQUE (R-XXXXX)"
        varchar name "NOT NULL"
        varchar email "UNIQUE, NOT NULL"
        varchar phone "NULL"
        varchar student_code "NULL"
        enum membership_type "undergraduate | postgraduate | faculty | staff"
        varchar address "NULL"
        int max_borrow "DEFAULT 5"
        enum status "active | inactive | suspended"
        datetime created_at "DEFAULT CURRENT_TIMESTAMP"
        datetime updated_at "ON UPDATE"
    }

    BORROWS {
        int id PK "AUTO_INCREMENT"
        varchar borrow_code "UNIQUE (TRX-XXXX)"
        int reader_id FK "NOT NULL"
        int book_id FK "NOT NULL"
        date borrow_date "NOT NULL"
        date due_date "NOT NULL"
        date return_date "NULL"
        enum status "borrowed | returned | overdue"
        decimal penalty "DEFAULT 0.00"
        text notes "NULL"
        datetime created_at "DEFAULT CURRENT_TIMESTAMP"
    }

    READERS ||--o{ BORROWS : "borrows"
    BOOKS ||--o{ BORROWS : "is borrowed in"
```

---

### 6.2 Table Descriptions

#### Table: `users` — Authentication & Admin Accounts

| Column | Data Type | Constraints | Description |
|--------|-----------|-------------|-------------|
| `id` | INT | PK, AUTO_INCREMENT | Unique identifier for the user. |
| `name` | VARCHAR(100) | NOT NULL | Full name of the staff/admin. |
| `email` | VARCHAR(150) | UNIQUE, NOT NULL | Login email. |
| `password` | VARCHAR(255) | NOT NULL | Bcrypt hash of the user password. |
| `role` | ENUM('admin','librarian','staff') | DEFAULT 'librarian' | Authorization role. |
| `avatar_url` | VARCHAR(500) | NULL | URL for profile avatar. |
| `created_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | Timestamp of registration. |

---

#### Table: `books` — Catalog Records

| Column | Data Type | Constraints | Description |
|--------|-----------|-------------|-------------|
| `id` | INT | PK, AUTO_INCREMENT | Unique identifier for the book entry. |
| `book_code` | VARCHAR(20) | UNIQUE, NOT NULL | Human-readable ID (e.g., `BK-001`). |
| `title` | VARCHAR(300) | NOT NULL | Book Title. |
| `author` | VARCHAR(200) | NOT NULL | Author Name. |
| `isbn` | VARCHAR(20) | NULL | ISBN-10 or ISBN-13 index. |
| `category` | VARCHAR(100) | DEFAULT 'General' | Book Category / Genre classification. |
| `publisher` | VARCHAR(200) | NULL | Publishing house. |
| `publish_year` | INT | NULL | Year of publication. |
| `quantity` | INT | DEFAULT 1 | Total number of copies owned. |
| `available` | INT | DEFAULT 1 | Current quantity available for loan. |
| `cover_url` | VARCHAR(500) | NULL | Thumbnail image URL. |
| `description` | TEXT | NULL | Book synopsis / summary notes. |
| `status` | ENUM('available','borrowed','lost') | DEFAULT 'available' | Status filter flag. |
| `created_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | Creation date. |
| `updated_at` | DATETIME | ON UPDATE CURRENT_TIMESTAMP | Modified date. |

> **Business Logic:** `available` copy count represents: `quantity - SUM(active loans)`. The `status` field is automatically set to `'borrowed'` when `available = 0`, and set to `'available'` when `available > 0`.

---

#### Table: `readers` — Library Members

| Column | Data Type | Constraints | Description |
|--------|-----------|-------------|-------------|
| `id` | INT | PK, AUTO_INCREMENT | Unique identifier for the reader. |
| `reader_code` | VARCHAR(20) | UNIQUE, NOT NULL | Member registration code (e.g., `R-10001`). |
| `name` | VARCHAR(100) | NOT NULL | Full name of the reader. |
| `email` | VARCHAR(150) | UNIQUE, NOT NULL | Contact email address. |
| `phone` | VARCHAR(20) | NULL | Contact mobile number. |
| `student_code` | VARCHAR(20) | NULL | Academic identifier / student ID code. |
| `membership_type`| ENUM('undergraduate','postgraduate','faculty','staff')| DEFAULT 'undergraduate'| Membership role type. |
| `address` | VARCHAR(300) | NULL | Physical address. |
| `max_borrow` | INT | DEFAULT 5 | Active lending limit for the member. |
| `status` | ENUM('active','inactive','suspended') | DEFAULT 'active' | Account state flag. |
| `created_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | Card issuance date. |
| `updated_at` | DATETIME | ON UPDATE CURRENT_TIMESTAMP | Registration edit date. |

> **Business Rule:** Only readers with `status = 'active'` are allowed to check out books.

---

#### Table: `borrows` — Lending Transactions

| Column | Data Type | Constraints | Description |
|--------|-----------|-------------|-------------|
| `id` | INT | PK, AUTO_INCREMENT | Unique transaction identifier. |
| `borrow_code` | VARCHAR(20) | UNIQUE, NOT NULL | Code identifier (e.g., `TRX-8902`). |
| `reader_id` | INT | FK -> readers(id), NOT NULL | ID of borrowing reader. |
| `book_id` | INT | FK -> books(id), NOT NULL | ID of borrowed book. |
| `borrow_date` | DATE | NOT NULL | Date book was checked out. |
| `due_date` | DATE | NOT NULL | Return deadline. |
| `return_date` | DATE | NULL | Actual date book was returned. |
| `status` | ENUM('borrowed','returned','overdue')| DEFAULT 'borrowed' | Loan state flag. |
| `penalty` | DECIMAL(10,2) | DEFAULT 0.00 | Penalty fee assessed for late returns. |
| `notes` | TEXT | NULL | Librarian remark notes. |
| `created_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | Log timestamp. |

> **Foreign Keys:**
> - `reader_id` references `readers(id)`
> - `book_id` references `books(id)`
> - Both keys enforce `ON DELETE RESTRICT` (preventing delete actions on readers/books linked to active borrowing transactions).
>
> **Business Rules:**
> - Creating a borrow decrements `books.available` by 1.
> - Returning a borrow increments `books.available` by 1.
> - Auto Overdue Routine: A cron or runtime check assesses: If `due_date < CURDATE()` AND `status = 'borrowed'` -> set `status = 'overdue'`.
> - Fines logic: `penalty = rate_per_day * days_overdue`.

---

### 6.3 Table Relations Mapping

| Relationship | Type | Description |
|--------------|------|-------------|
| `readers` ➔ `borrows` | 1 : N | One reader can have multiple borrowing history records. |
| `books` ➔ `borrows` | 1 : N | One catalog book entry can be checked out multiple times in separate transactions. |
| `users` ➔ System | N/A | Users manage transactions but are not logged as foreign keys in borrowing history (logged audits are decoupled). |

---

### 6.4 SQL Script — Create Database Schema

```sql
-- =============================================
-- Smart Library Management System
-- Database Schema (MySQL 8.0+)
-- =============================================

CREATE DATABASE IF NOT EXISTS smart_library
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

USE smart_library;

-- Table: users (authentication)
CREATE TABLE IF NOT EXISTS users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(150) NOT NULL,
  password VARCHAR(255) NOT NULL COMMENT 'bcrypt hashed',
  role ENUM('admin', 'librarian', 'staff') NOT NULL DEFAULT 'librarian',
  avatar_url VARCHAR(500) DEFAULT NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  UNIQUE INDEX idx_users_email (email)
) ENGINE=InnoDB;

-- Table: books (catalog)
CREATE TABLE IF NOT EXISTS books (
  id INT AUTO_INCREMENT PRIMARY KEY,
  book_code VARCHAR(20) NOT NULL COMMENT 'BK-001, BK-002...',
  title VARCHAR(300) NOT NULL,
  author VARCHAR(200) NOT NULL,
  isbn VARCHAR(20) DEFAULT NULL,
  category VARCHAR(100) NOT NULL DEFAULT 'General',
  publisher VARCHAR(200) DEFAULT NULL,
  publish_year INT DEFAULT NULL,
  quantity INT NOT NULL DEFAULT 1,
  available INT NOT NULL DEFAULT 1,
  cover_url VARCHAR(500) DEFAULT NULL,
  description TEXT DEFAULT NULL,
  status ENUM('available', 'borrowed', 'lost') NOT NULL DEFAULT 'available',
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  UNIQUE INDEX idx_books_code (book_code),
  INDEX idx_books_category (category),
  INDEX idx_books_status (status),
  FULLTEXT INDEX idx_books_search (title, author)
) ENGINE=InnoDB;

-- Table: readers (members)
CREATE TABLE IF NOT EXISTS readers (
  id INT AUTO_INCREMENT PRIMARY KEY,
  reader_code VARCHAR(20) NOT NULL COMMENT 'R-10001, R-10002...',
  name VARCHAR(100) NOT NULL,
  email VARCHAR(150) NOT NULL,
  phone VARCHAR(20) DEFAULT NULL,
  student_code VARCHAR(30) DEFAULT NULL,
  membership_type ENUM('undergraduate', 'postgraduate', 'faculty', 'staff') NOT NULL DEFAULT 'undergraduate',
  address TEXT DEFAULT NULL,
  max_borrow INT NOT NULL DEFAULT 5,
  status ENUM('active', 'inactive', 'suspended') NOT NULL DEFAULT 'active',
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  UNIQUE INDEX idx_readers_code (reader_code),
  UNIQUE INDEX idx_readers_email (email),
  INDEX idx_readers_status (status),
  INDEX idx_readers_student (student_code)
) ENGINE=InnoDB;

-- Table: borrows (transactions)
CREATE TABLE IF NOT EXISTS borrows (
  id INT AUTO_INCREMENT PRIMARY KEY,
  borrow_code VARCHAR(20) NOT NULL COMMENT 'TRX-0001, TRX-0002...',
  reader_id INT NOT NULL,
  book_id INT NOT NULL,
  borrow_date DATE NOT NULL,
  due_date DATE NOT NULL,
  return_date DATE DEFAULT NULL,
  status ENUM('borrowed', 'returned', 'overdue') NOT NULL DEFAULT 'borrowed',
  penalty DECIMAL(10,2) NOT NULL DEFAULT 0.00,
  notes TEXT DEFAULT NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  UNIQUE INDEX idx_borrows_code (borrow_code),
  INDEX idx_borrows_reader (reader_id),
  INDEX idx_borrows_book (book_id),
  INDEX idx_borrows_status (status),
  INDEX idx_borrows_due (due_date),
  CONSTRAINT fk_borrows_reader FOREIGN KEY (reader_id) REFERENCES readers(id)
    ON DELETE RESTRICT ON UPDATE CASCADE,
  CONSTRAINT fk_borrows_book FOREIGN KEY (book_id) REFERENCES books(id)
    ON DELETE RESTRICT ON UPDATE CASCADE
) ENGINE=InnoDB;

-- Seed Data: System Admin Account (password: admin123)
INSERT INTO users (name, email, password, role) VALUES (
  'System Admin',
  'admin@university.edu',
  '$2a$10$0647ngX0qHVBGOkduh9Zj.zZsIWlwI5X.RkXKfiNhYd8UPWtLQ4LO',
  'admin'
) ON DUPLICATE KEY UPDATE name = name;
```

---

## 7. Architectural Decisions & Guardrails

| System Aspect | Architecture Detail |
|---|---|
| **Authentication & Session** | Signed JSON Web Tokens (JWT) sent via HTTP Authorization Bearer headers (7-day validity). Password storage uses bcrypt hashes with 10 salt rounds. |
| **SQL Injection Defense** | Standard parameterized queries using mysql2 prepared statement APIs across all route controllers. |
| **Data Integrity & Consistency** | Lending operations check reader state and decrement book copy availability concurrently. They are wrapped in serializable/row-locked transactions (`BEGIN TRANSACTION` -> `SELECT ... FOR UPDATE` -> `COMMIT`). |
| **Cascading Restraints** | Foreign keys utilize `ON DELETE RESTRICT` mapping. Deleting catalog books or readers that are associated with existing transaction logs is blocked. |
| **Auto Code Generation** | Prefixed auto-incremented identifiers: Book (`BK-XXX`), Reader (`R-XXXXX`), Borrow (`TRX-XXXX`). |
