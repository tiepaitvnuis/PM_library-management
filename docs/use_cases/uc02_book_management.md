# UC02: Book Management

| Attribute | Details |
|-----------|---------|
| **Use Case ID** | UC02 |
| **Name** | Book Management |
| **Actor** | Admin, Librarian, Staff |
| **Description** | Allows searching, viewing, adding, updating, and deleting books in the library. Supports filtering by genre/category, availability status, and sorting. |
| **Pre-conditions** | User is logged in with a valid JWT token. |
| **Post-conditions** | Book data is updated in the `books` table. |

**Main Flow — View & Search Books:**
1. User navigates to `/books`, triggering `GET /api/books?page=1&limit=10`.
2. The system renders the book table: Book Code, Title, Author, Category, Total Qty, Available Qty, Status.
3. User types a query into the search bar; the system filters results by title, author, book_code, or ISBN.
4. User applies filters (e.g., Category, Status) with server-side pagination.
5. Quick autocomplete search: `GET /api/books/search?q=keyword` (returns up to 10 matching records).

**Sub-flow — Add New Book:**
1. User clicks "Add New Book" to open the registration form modal.
2. User inputs: Title (*), Author (*), ISBN, Category, Publisher, Publish Year, Quantity, Cover Image URL, Description.
3. The system queries the database for the last book code and increments it (e.g., `BK-005` -> `BK-006`).
4. INSERT record into the `books` table with `status = 'available'` and `available = quantity`.

**Sub-flow — Update Book Info:**
1. User clicks Edit -> modal opens pre-filled -> user modifies data -> `PUT /api/books/:id`.
2. If `quantity` is modified, the system recalculates: `available = new_quantity - borrowed_copies_count`.
3. If `available` drops to `0`, `status` is automatically set to `'borrowed'`. If `available > 0`, it is set back to `'available'`.

**Sub-flow — Delete Book:**
1. User clicks Delete -> confirms prompt -> `DELETE /api/books/:id`.
2. The system checks if there are active loans (`borrowed` or `overdue`) for this book.
3. If no active loans exist, the record is removed.

**Exception Flows:**
- Missing mandatory fields (Title, Author) -> HTTP 400 Bad Request.
- Attempting to delete a book with active loans -> HTTP 400 "Cannot delete book with active borrows".
- Target book not found -> HTTP 404 Not Found.

```mermaid
sequenceDiagram
    actor Lib as Librarian
    participant FE as Books.jsx
    participant API as Backend API
    participant DB as MySQL

    Note over Lib,DB: Add New Book
    Lib->>FE: Click "Add New Book" & fill form
    FE->>API: POST /api/books { title, author, category, quantity... }
    API->>API: Validate fields
    API->>DB: SELECT book_code ORDER BY id DESC LIMIT 1
    DB-->>API: "BK-005"
    API->>API: Generate code "BK-006"
    API->>DB: INSERT INTO books (...)
    API-->>FE: { success, data: newBook }
    FE-->>Lib: Refresh book list + notify success

    Note over Lib,DB: Delete Book
    Lib->>FE: Click Delete & Confirm
    FE->>API: DELETE /api/books/:id
    API->>DB: SELECT COUNT(*) FROM borrows WHERE book_id=? AND status IN ('borrowed','overdue')
    alt No Active Borrows
        API->>DB: DELETE FROM books WHERE id=?
        API-->>FE: Delete success
    else Active Borrows Exist
        API-->>FE: 400 "Cannot delete book with active borrows"
    end
```
