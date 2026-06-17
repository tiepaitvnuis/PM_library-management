# UC04: Book Borrowing

| Attribute | Details |
|-----------|---------|
| **Use Case ID** | UC04 |
| **Name** | Book Borrowing (Issue Book) |
| **Actor** | Admin, Librarian, Staff |
| **Description** | Registers a new book borrow transaction. Enforces business rules (membership check, borrowing quota limit, and book availability) under SQL transaction isolation. |
| **Pre-conditions** | Reader card is `active`, book `available > 0`, and reader active loans < `max_borrow`. |
| **Post-conditions** | A borrow record is added with status `'borrowed'`, and `books.available` is decremented by 1. |

**Main Flow (MySQL Transaction):**
1. Librarian selects a reader (via search), chooses a book, checks the borrow date and due date, and submits the transaction.
2. API endpoint is called: `POST /api/borrows`.
3. **BEGIN TRANSACTION**.
4. Check if the reader exists and has an `active` status.
5. Count active loans (`borrowed` or `overdue`) for the reader. If count >= `readers.max_borrow`, abort.
6. Check if the book exists and its available copy count > 0 (using `SELECT ... FOR UPDATE` to secure a row lock). If 0, abort.
7. Generate transaction code: `TRX-XXXX` (by incrementing the latest code).
8. INSERT a record into the `borrows` table with `status = 'borrowed'`, `borrow_date = today`, and `due_date`.
9. **[System auto]** UPDATE the `books` table: `available = available - 1`. If `available` reaches 0, set `status = 'borrowed'`.
10. **COMMIT**.

**Exception Flows (triggering transaction ROLLBACK):**
- Reader status is suspended or expired -> HTTP 400 "Reader not found or not active".
- Reader has reached maximum allowed concurrent borrows -> HTTP 400 "Reader has reached max borrow limit".
- Book out of stock -> HTTP 400 "Book is not available for borrowing".

```mermaid
sequenceDiagram
    actor Lib as Librarian
    participant API as Backend API
    participant DB as MySQL

    Lib->>API: POST /api/borrows { reader_id, book_id, borrow_date, due_date }
    API->>DB: BEGIN TRANSACTION
    API->>DB: SELECT * FROM readers WHERE id=? AND status='active'
    DB-->>API: Reader verified ✅
    API->>DB: SELECT COUNT(*) FROM borrows WHERE reader_id=? AND status IN ('borrowed','overdue')
    DB-->>API: Active loans: 2 / Max limit: 5 ✅
    API->>DB: SELECT * FROM books WHERE id=? FOR UPDATE
    DB-->>API: Book available (copies: 3) ✅
    API->>DB: INSERT INTO borrows (borrow_code, reader_id, book_id, ...)
    API->>DB: UPDATE books SET available = available - 1
    API->>DB: COMMIT
    API-->>Lib: Borrow transaction successful
```
