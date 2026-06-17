# UC07: Reports & Statistics

| Attribute | Details |
|-----------|---------|
| **Use Case ID** | UC07 |
| **Name** | Reports & Statistics |
| **Actor** | Admin, Librarian, Staff |
| **Description** | Renders analytical charts, metrics, and list aggregates showing circulation volume, overdue status, genre trends, and allows exporting reports. |
| **Pre-conditions** | User is logged in. |

**Main Flow — General Dashboard Overview:**
1. Navigate to `/dashboard`, requesting `GET /api/dashboard/stats`.
2. API calculates and returns 5 core KPI metrics:
   - Total Books (count of all physical items in stock)
   - Available copies (copies currently on shelves)
   - Borrowed copies (copies currently issued to readers)
   - Overdue count (loans matching overdue condition)
   - Total Readers (count of registered library members)
3. Displays "Recent Borrowing Activity" panel representing the 10 most recent transactions.
4. Quick actions panel provides direct routes to create books, readers, or borrow transactions.

**Sub-flow — Circulation Trend Charts:**
1. Request `GET /api/dashboard/trends` -> backend groups borrows and returns by month for the last 6 months.
2. Frontend renders a BarChart comparing borrowing vs returning activities.

**Sub-flow — Book Genre Distribution:**
1. Dashboard uses genre statistics from the stats endpoint.
2. Renders a PieChart/Donut representing book volume by category.

**Sub-flow — Advanced Reports Section:**
1. Navigate to `/reports` page.
2. View metrics: Circulation Volume, New Members, Overdue Returns, Total Fines Collected.
3. Charts: Circulation trends, category density, and Top Circulated Books list.
4. Export: Click "Export PDF" or "Export Excel" to compile report data into files.

```mermaid
sequenceDiagram
    actor Lib as Librarian
    participant FE as Frontend
    participant API as Backend API
    participant DB as MySQL

    Lib->>FE: Navigate to /dashboard
    FE->>API: GET /api/dashboard/stats
    API->>DB: SELECT COUNT(*), SUM(quantity), SUM(available) FROM books
    API->>DB: SELECT COUNT(*) FROM borrows WHERE status='overdue'
    API->>DB: SELECT COUNT(*) FROM readers
    API->>DB: SELECT category, COUNT(*) FROM books GROUP BY category
    API-->>FE: Return stats & category distribution

    FE->>API: GET /api/dashboard/recent
    API->>DB: SELECT borrows JOIN readers JOIN books ORDER BY created_at DESC LIMIT 10
    API-->>FE: Return recent activity records

    FE->>API: GET /api/dashboard/trends
    API->>DB: SELECT month, COUNT(*) borrowed, SUM(returned) FROM borrows GROUP BY month
    API-->>FE: Return monthly trends
    
    FE-->>Lib: Render charts, KPI cards, and activity tables
```
