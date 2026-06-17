# UC08: System Configuration

| Attribute | Details |
|-----------|---------|
| **Use Case ID** | UC08 |
| **Name** | System Configuration |
| **Actor** | **Admin only** (Librarian/Staff can view, but write actions are blocked) |
| **Description** | Sets global settings for borrowing times, fine multipliers, automatic reminders, and manages staff account provisioning. |
| **Pre-conditions** | Logged-in user role is `'admin'`. |

**Main Flow — Settings Management:**
1. Admin navigates to `/settings`.
2. Admin configures the following preferences:

| Setting Parameter | Default Value | Description |
|-------------------|---------------|-------------|
| **Library Name** | University Central Library & Archives | Official name of the library system. |
| **Max Borrow Days** | 14 | Lending period limit (days). |
| **Max Books Per Reader** | 5 | Quota of concurrent active borrows allowed. |
| **Overdue Fee Per Day** | $1.50 | Fee rate per day for late returns. |

3. Click "Save preferences" to save system variables.

**Sub-flow — Communication & Notification Settings:**
1. Toggle "Dispatch Email Alerts" (turn system notification emails on/off).
2. Toggle "Auto Reminders" and adjust "Reminder Days Before Due" (default: 3 days before expiry).

**Sub-flow — Reset System Settings:**
1. Click "Reset defaults" -> restores parameters to default values.

**Role Enforcement:**
- Librarian/Staff: Settings fields are disabled, and staff provisioning controls are hidden.
- Admin: Full read/write access.
