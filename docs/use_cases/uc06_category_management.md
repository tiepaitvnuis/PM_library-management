# UC06: Category Management

| Attribute | Details |
|-----------|---------|
| **Use Case ID** | UC06 |
| **Name** | Category Management |
| **Actor** | Admin, Librarian, Staff |
| **Description** | Allows library staff to define, update, and manage book categories (Genre Indexes) to organize resources. |
| **Pre-conditions** | User is logged in. |
| **Notes** | Supported in the Frontend UI (local state management), ready for integration. |

**Main Flow — View Categories:**
1. Navigate to `/categories`.
2. Displays Category Code, Name, Book Count, and Status (`active`/`inactive`).
3. Allows filtering and searching.

**Sub-flow — Create Category Index:**
1. User clicks "Create Category Index" to open form.
2. User inputs: Category Name (*), Index Code (* - max 5 characters, auto-uppercased), Status, and Description.
3. System assigns ID `CAT-001`... and saves to state.

**Sub-flow — Edit / Delete Category:**
- Edit: Click Edit -> update attributes -> save.
- Delete: Click Delete -> confirms dialog -> remove from list.

**Exception Flows:**
- Missing Name or Code -> Frontend alerts: "Category Name and Index Code are required".
