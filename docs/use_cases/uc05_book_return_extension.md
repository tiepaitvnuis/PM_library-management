# UC05: Book Return & Extension

| Attribute | Details |
|-----------|---------|
| **Use Case ID** | UC05 |
| **Name** | Book Return & Extension |
| **Actor** | Admin, Librarian, Staff; **System** (overdue agent) |
| **Description** | Handles returning a borrowed book (and applying late fees if overdue), extending a due date, and viewing overdue loan lists. |
| **Pre-conditions** | An active borrow record exists with status `'borrowed'` or `'overdue'`. |
| **Post-conditions** | On Return: status changes to `'returned'`, `books.available` increments by 1. On Extension: `due_date` is updated. |

**Main Flow — Return Book (MySQL Transaction):**
1. Librarian clicks "Return" on a active borrow record -> calls `PUT /api/borrows/:id/return`.
2. **BEGIN TRANSACTION**.
3. Retrieve borrow transaction matching ID (must be `'borrowed'` or `'overdue'`).
4. **[System auto]** Calculate penalty: If `today > due_date`, calculate: `penalty = ceil((today - due_date) / 1 day) * $1.00` (or the rate configured in settings).
5. UPDATE `borrows`: `status = 'returned'`, `return_date = today`, `penalty = computed_value`.
6. **[System auto]** UPDATE `books` table: `available = available + 1`. If `available > 0` and status was `'borrowed'`, change to `'available'`.
7. **COMMIT**.
8. Return transaction response and show final penalty amount.

**Sub-flow — Extend Borrowing Period:**
1. Librarian clicks "Extend" and selects a new due date -> calls `PUT /api/borrows/:id/extend` with `{ newDueDate }`.
2. Verify that `newDueDate > current_due_date`.
3. UPDATE `borrows` table: `due_date = newDueDate`. If status was `'overdue'`, reset it to `'borrowed'`.

**Sub-flow — View Overdue Loans:**
1. Request `GET /api/borrows/overdue`.
2. Returns records where `status = 'overdue'` or (`status = 'borrowed'` AND `due_date < current_date`).
3. **[System auto]** Runs verification query to automatically flag overdue borrows in the database.

**Sub-flow — View Reader Circulation History:**
1. Request `GET /api/borrows/history/:readerId`.
2. Returns list of all borrowing transactions for the specified reader with nested book data, sorted newest first.

**Exception Flows:**
- Borrow record already returned -> HTTP 400 "Borrow not found or already returned".
- New due date is prior to or equal to current due date -> HTTP 400 "New due date must be after current due date".

```mermaid
sequenceDiagram
    actor Lib as Librarian
    participant API as Backend API
    participant DB as MySQL

    Note over Lib,DB: Return Book
    Lib->>API: PUT /api/borrows/:id/return
    API->>DB: BEGIN TRANSACTION
    API->>DB: SELECT * FROM borrows WHERE id=? AND status IN ('borrowed','overdue')
    DB-->>API: Borrow record (due_date = 15 days ago)
    API->>API: Calculate late fee: 15 days * $1.00 = $15.00
    API->>DB: UPDATE borrows SET status='returned', return_date=today, penalty=15.00
    API->>DB: UPDATE books SET available = available + 1
    API->>DB: COMMIT
    API-->>Lib: Return processed. Penalty: $15.00

    Note over Lib,DB: Extend Due Date
    Lib->>API: PUT /api/borrows/:id/extend { newDueDate: "2026-07-01" }
    API->>DB: SELECT * FROM borrows WHERE id=?
    API->>API: Verify newDueDate > current due_date
    API->>DB: UPDATE borrows SET due_date='2026-07-01', status='borrowed'
    API-->>Lib: Extension successful
```
