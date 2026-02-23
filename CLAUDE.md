# CLAUDE.md — AI Assistant Guide for `grad_proto`

This file provides context and conventions for AI assistants (Claude, Copilot, etc.) working on this codebase.

---

## Project Overview

**Name:** いってら〜A高校〜 (Itterara ~ A High School)
**Type:** PHP web application (student assignment / graduation project)
**Purpose:** A graduation alumni communication app that allows users (teachers and alumni) to register, log in, and manage post-graduation status information.
**Deployed at:** http://www.whitemarmot50.sakura.ne.jp/php_assignment05/index.php

**Language stack:**
- Backend: PHP 8.2.4 (no framework — vanilla PHP)
- Database: MariaDB 10.4.28 via PDO
- Frontend: HTML + Tailwind CSS 3 (CDN) + jQuery (CDN)
- No build step required — files are served directly by the PHP web server

---

## Directory Structure

```
grad_proto/
├── index.php           # User registration form (entry point for new users)
├── login.php           # Login form
├── login_act.php       # Login authentication + role-based redirect
├── post_confirm.php    # Registration confirmation page (review before submit)
├── insert.php          # Inserts new user into userinfo_table
├── alumni_info.php     # Alumni detail registration form
├── alumni_info_act.php # Inserts alumni details into alumniinfo_table
├── alumni_top.php      # Alumni landing page (stub)
├── teacher_top.php     # Teacher landing page (stub)
├── logout.php          # Session destruction + redirect to login
├── funcs.php           # Shared utility functions (DB, session, XSS, redirect)
├── css/
│   └── style.css       # Custom CSS (minimal; Tailwind handles most styling)
├── js/
│   └── main.js         # jQuery-based interactivity
├── alumniinfo_table.sql  # SQL dump for alumni detail table (with sample data)
├── userinfo_table.sql    # SQL dump for user accounts table (with sample data)
└── README.md           # Project submission notes (in Japanese)
```

---

## Page Flow / Application Architecture

### Unauthenticated flow (registration)
```
index.php  →  post_confirm.php  →  insert.php  →  login.php
```

### Authentication flow
```
login.php  →  login_act.php
                ├─ user_type = "教員"   → teacher_top.php
                └─ user_type = "卒業生"
                      ├─ no detail row  → alumni_info.php → alumni_info_act.php → alumni_top.php
                      └─ detail exists  → alumni_top.php
```

### Logout flow
```
logout.php  →  login.php
```

---

## Database Schema

### `userinfo_table`
| Column       | Type         | Notes                              |
|--------------|--------------|------------------------------------|
| id           | INT PK AI    | Auto-increment primary key         |
| user_type    | VARCHAR      | `"教員"` (teacher) or `"卒業生"` (alumni) |
| name         | VARCHAR      | Display name                       |
| email        | VARCHAR      | Used as login credential           |
| user_pw      | VARCHAR      | bcrypt-hashed password             |
| created_at   | TIMESTAMP    | Auto-set on insert                 |
| updated_at   | TIMESTAMP    | Auto-updated on change             |

### `alumniinfo_table`
| Column          | Type      | Notes                                              |
|-----------------|-----------|----------------------------------------------------|
| id              | INT PK AI | Auto-increment primary key                         |
| user_id         | INT FK    | References `userinfo_table.id`                     |
| graduation_year | INT       | Year of graduation                                 |
| status          | VARCHAR   | `"在学中"` / `"浪人中"` / `"就職・その他"`           |
| organization    | VARCHAR   | School or company name                             |
| department      | VARCHAR   | Faculty/department or job type                     |
| created_at      | TIMESTAMP |                                                    |
| updated_at      | TIMESTAMP |                                                    |

---

## Shared Functions (`funcs.php`)

All pages use `require_once('funcs.php')`. Key functions:

| Function        | Purpose                                                                 |
|-----------------|-------------------------------------------------------------------------|
| `h($str)`       | XSS protection — wraps `htmlspecialchars($str, ENT_QUOTES, 'UTF-8')`   |
| `db_conn()`     | Returns a PDO connection. **Credentials must be set here before use.**  |
| `redirect($url)`| Sends `Location:` header and exits                                      |
| `sql_error($stmt)` | Prints PDO error info and exits on SQL failure                       |
| `loginCheck()`  | Validates session; regenerates session ID on each check (CSRF guard)    |

---

## Authentication & Session Conventions

- Sessions are started with `session_start()` at the top of any page that needs auth.
- On successful login (`login_act.php`), the following session variables are set:
  - `$_SESSION['chk_ssid']` — mirrors `session_id()` for fixation protection
  - `$_SESSION['user_id']` — integer PK from `userinfo_table`
  - `$_SESSION['name']` — display name
  - `$_SESSION['user_type']` — `"教員"` or `"卒業生"`
- `loginCheck()` must be called at the top of every protected page. It validates `chk_ssid` and regenerates the session ID.
- Passwords are hashed with `password_hash($pw, PASSWORD_DEFAULT)` (bcrypt) and verified with `password_verify()`.

---

## Security Conventions

Always follow these patterns when adding or editing code:

1. **XSS:** All user-supplied output must go through `h()`. Never echo raw `$_POST` or `$_GET` data into HTML.
2. **SQL injection:** Always use PDO prepared statements with `bindValue()`. Never interpolate variables into SQL strings.
3. **Session fixation:** Call `session_regenerate_id(true)` and sync `$_SESSION['chk_ssid']` after any privilege change.
4. **Auth gate:** Add `loginCheck()` at the top of any page that requires login.
5. **Database credentials:** Never hard-code credentials in tracked files. The `db_conn()` function in `funcs.php` has commented-out local and Sakura server slots — fill in the appropriate block for each environment.

---

## Database Connection Setup

`funcs.php` contains two commented credential blocks. Uncomment and fill in the one matching your environment:

```php
// Local (XAMPP/MAMP)
$db_name = "gs_db_graduationwork";
$db_host = "localhost";
$db_id   = "root";
$db_pw   = "";  // MAMP: "root", XAMPP/Windows: ""

// Sakura Server (production)
$db_name = "<sakura_db_name>";
$db_host = "<sakura_db_host>";
$db_id   = "<sakura_db_user>";
$db_pw   = "<sakura_db_password>";
```

Import the SQL dumps to initialise the database:
```bash
mysql -u root -p gs_db_graduationwork < userinfo_table.sql
mysql -u root -p gs_db_graduationwork < alumniinfo_table.sql
```

---

## Frontend Conventions

- **Tailwind CSS** is loaded via CDN on every page. No `npm` or build step needed.
- Custom theme colors are defined inline in a `<script>` block on each page:
  ```js
  tailwind.config = {
      theme: {
          extend: {
              colors: {
                  school: { DEFAULT: '#b1284b', dark: '#8a1f3a' }
              }
          }
      }
  }
  ```
  Use `bg-school`, `text-school`, `hover:bg-school-dark`, etc. for brand colors.
- **jQuery 3.6.0** (most pages) or **3.7.1** (`alumni_info.php`) is loaded via CDN. Use jQuery for DOM manipulation and event handling.
- `css/style.css` provides minimal custom rules that Tailwind utilities cannot cover.
- `js/main.js` contains shared jQuery logic (loaded at page bottom via `<script src="js/main.js">`).

---

## User Types

| Japanese    | Role     | Routing after login                                      |
|-------------|----------|----------------------------------------------------------|
| `教員`      | Teacher  | → `teacher_top.php`                                      |
| `卒業生`    | Alumni   | → `alumni_info.php` (first login) or `alumni_top.php`    |

---

## Development Workflow

There is no build pipeline. The workflow is:

1. Edit PHP/HTML/CSS/JS files directly.
2. Deploy to a PHP-capable web server (local XAMPP/MAMP or Sakura shared hosting).
3. Verify in browser.

**No automated tests exist.** Manual testing in the browser is the current approach.

**Linting/formatting:** No tools are configured. Follow the existing code style:
- 4-space indentation in PHP
- Tailwind utility classes for all layout/styling where possible
- Keep Japanese UI strings as-is (the UI language is Japanese)

---

## Known Limitations & Planned Work (from README)

- `teacher_top.php` and `alumni_top.php` are currently stubs (1-line placeholders).
- Alumni profile editing is not yet implemented (planned for the top page).
- Multiple features are planned for the top pages but not yet built.
- jQuery version is inconsistent (`alumni_info.php` uses 3.7.1 while other pages use 3.6.0) — consolidate to 3.7.1 when touching those files.

---

## File Encoding & Language

- All PHP and HTML files use **UTF-8** encoding.
- UI labels, comments, and variable names frequently use **Japanese**. Preserve Japanese text exactly as-is.
- Character encoding is set via `<meta charset="UTF-8">` in HTML and `charset=utf8` in the PDO DSN.
