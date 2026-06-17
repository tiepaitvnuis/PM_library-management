# UC03: Reader Management

| Attribute | Details |
|-----------|---------|
| **Use Case ID** | UC03 |
| **Name** | Reader Management |
| **Actor** | Admin, Librarian, Staff |
| **Description** | Allows registration, profile updates, deletion of reader cards, and checking reader borrowing statistics. |
| **Pre-conditions** | User is logged in. |
| **Post-conditions** | Reader records are updated in the `readers` table. |

**Main Flow — View & Search Readers:**
1. User navigates to `/readers`, triggering `GET /api/readers?page=1&limit=10`.
2. System renders the reader table: Reader Code, Name, Email, Phone, Student Code, Membership Type, Status, Active Borrows.
3. Supports search by name, student code, reader code, and email, alongside membership status filtering.

**Sub-flow — Register Reader:**
1. User clicks "Register Reader" -> inputs: Name (*), Email (*), Phone, Student Code, Membership Type (`undergraduate`, `postgraduate`, `faculty`, `staff`), Address.
2. The system checks email uniqueness.
3. The system auto-generates a reader code: `R-10001` -> increments -> `R-10002` etc.
4. INSERT record into the `readers` table with `status = 'active'`.

**Sub-flow — Update Reader Profile:**
1. User clicks Edit -> modifies fields -> `PUT /api/readers/:id`.
2. If email is edited, uniqueness checks are performed (excluding current ID).

**Sub-flow — Delete Reader:**
1. User clicks Delete -> `DELETE /api/readers/:id`.
2. The system ensures that the reader has 0 active borrowings.

**Sub-flow — Check Detailed Borrowing Stats:**
1. Call `GET /api/readers/:id`.
2. Returns reader details along with aggregated `borrow_stats`: `total_borrows`, `active_borrows`, `overdue_count`, and `total_penalty`.

**Exception Flows:**
- Duplicate email registration -> HTTP 409 "Email already registered".
- Deleting reader with pending book returns -> HTTP 400 "Cannot delete reader with active borrows".

```mermaid
sequenceDiagram
    actor Lib as Librarian
    participant API as Backend API
    participant DB as MySQL

    Note over Lib,DB: Register Reader
    Lib->>API: POST /api/readers { name, email, membership_type... }
    API->>DB: SELECT id FROM readers WHERE email = ?
    alt Email Available
        API->>DB: SELECT reader_code ORDER BY id DESC LIMIT 1
        API->>API: Generate code "R-10003"
        API->>DB: INSERT INTO readers (...)
        API-->>Lib: { success, data: newReader }
    else Email Taken
        API-->>Lib: 409 "Email already registered"
    end

    Note over Lib,DB: View Reader Details & Stats
    Lib->>API: GET /api/readers/:id
    API->>DB: SELECT * FROM readers WHERE id = ?
    API->>DB: SELECT COUNT(*), SUM(CASE WHEN status='borrowed'...) FROM borrows WHERE reader_id = ?
    API-->>Lib: { reader, borrow_stats: { total, active, overdue, penalty } }
```
