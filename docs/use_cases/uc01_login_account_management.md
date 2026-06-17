# UC01: Login & Account Management

| Attribute | Details |
|-----------|---------|
| **Use Case ID** | UC01 |
| **Name** | Login & Account Management |
| **Actor** | Admin, Librarian, Staff |
| **Description** | Users log in to the system using their email and password to access their profile. The Admin can also provision new staff accounts. |
| **Pre-conditions** | The user account must exist in the database (except when an Admin is creating a new staff account). |
| **Post-conditions** | The user is issued a JWT token (valid for 7 days) and redirected to the Dashboard. |

**Main Flow — Login:**
1. The user navigates to the `/login` page and inputs their email and password.
2. The frontend validates the input structure (e.g., valid email format, non-empty password).
3. The system queries the `users` database table by email.
4. The backend compares the submitted password with the stored bcrypt hash.
5. Upon verification, the backend signs a JWT token containing `id`, `email`, `role`, and `name`, valid for 7 days.
6. The backend returns the JWT token and basic user info to the frontend, which stores it in `localStorage`.
7. The user is redirected to `/dashboard`.

**Sub-flow — View Personal Profile:**
1. The frontend requests `GET /api/auth/profile` with the Bearer token in the header.
2. The backend authentication middleware verifies the token and returns the user's details (`id`, `name`, `email`, `role`, `avatar_url`, `created_at`).

**Sub-flow — Provision Staff Account (Admin only):**
1. The Admin navigates to Settings -> "Provision Staff Account".
2. The Admin inputs Name, Email, Password (minimum 6 characters), and selects the Role (`librarian` or `staff`).
3. The system verifies that the email does not already exist.
4. The backend hashes the password (bcrypt, salt rounds = 10) and inserts the record into the `users` table.

**Exception Flows:**
- Email not found or password mismatch -> HTTP 401 "Invalid email or password".
- Email already registered during provisioning -> HTTP 409 "Email already registered".
- Validation constraints fail (e.g., password < 6 characters) -> HTTP 400 Bad Request.

```mermaid
sequenceDiagram
    actor User as Librarian / Admin
    participant FE as Frontend
    participant API as Backend API
    participant DB as MySQL

    User->>FE: Input email + password
    FE->>API: POST /api/auth/login
    API->>DB: SELECT * FROM users WHERE email = ?
    DB-->>API: User record
    API->>API: bcrypt.compare(password, hash)
    alt Authentication Success
        API->>API: jwt.sign({ id, email, role, name })
        API-->>FE: { token, user }
        FE->>FE: localStorage.setItem(token)
        FE-->>User: Redirect to /dashboard
    else Authentication Failure
        API-->>FE: 401 Invalid credentials
        FE-->>User: Display error notification
    end
```
