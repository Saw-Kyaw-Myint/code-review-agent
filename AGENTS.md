# AGENTS.md — Care-wing (SCW) Project Guide

## Project Overview

**Care-wing** (Sompo Care Wing / SCW) is a Japanese long-term care (介護/kaigo) management system for home care service providers. It manages the full lifecycle of care delivery: patient management, care planning, caregiver scheduling, service recording, insurance billing, and reporting.

- **Version**: 4.0.7 (as of April 2026)
- **In production since**: 2012
- **Clients**: SOMPO Care, CloudCare, Orix, GTL, and others

---

## Tech Stack

| Layer           | Technology                                                 |
| --------------- | ---------------------------------------------------------- |
| Backend         | PHP 8.3 (procedural, no framework)                         |
| Database        | PostgreSQL 14 (Japanese locale ja_JP.utf8)                 |
| Frontend        | jQuery 1.x/2.x, jQuery UI, Bootstrap, server-rendered HTML |
| AI/Optimization | Python 3 + Google OR-Tools                                 |
| PDF             | mPDF, wkhtmltopdf                                          |
| Excel           | PHPSpreadsheet                                             |
| Caching         | Redis 7                                                    |
| Container       | Docker Compose (PHP+Apache, PostgreSQL, Redis, Mailpit)    |
| CI/CD           | GitLab CI with PHPUnit                                     |
| Deployment      | AWS (production), Docker (local dev)                       |

---

## Directory Structure

```
scw_src/
├── ssl/                        # Main application root (served by Apache)
│   ├── kanri/                  # Admin/management portal (357+ files)
│   │   ├── ai_planning/        # AI Care Plan feature (beta)
│   │   ├── shift_table/        # Shift scheduling (includes AI shift tool)
│   │   ├── common/             # Shared utilities (AccessLog, AppUtility, BaseController, Mail)
│   │   ├── dao/                # Data Access Objects
│   │   ├── model/              # Model classes
│   │   ├── logic_lib/          # AJAX handlers and DB function libraries
│   │   ├── views/              # Blade template views
│   │   ├── vendor/             # Composer dependencies
│   │   ├── tests/              # PHPUnit test suite
│   │   ├── css/, js/, images/  # Static assets
│   │   ├── inc_*.php           # Controller/routing files (100+ files)
│   │   ├── cls*.php            # Class files (Jisseki, Login, Kango, etc.)
│   │   └── version.php         # Version history log (2014–2026)
│   ├── smart/                  # Mobile/tablet portal for caregivers
│   ├── webapi/                 # REST API v6.0 (external integrations)
│   ├── api/                    # Internal API (mail notifications)
│   ├── python_1.1/             # Python AI services
│   │   └── AI_shift_scheduler/ # OR-Tools shift optimizer
│   ├── riyousya_etsuran/       # Patient self-service portal (read-only)
│   ├── orixFL/                 # Orix financial variant
│   └── maintenance/            # Maintenance page
├── db/                         # Database dumps and migration SQL
├── docker/                     # Docker config (Dockerfile, docker-compose.yml)
├── document/                   # 200+ DB schema docs (markdown, Japanese)
├── script/                     # Cron jobs and maintenance scripts
├── ci/                         # CI/CD pipeline config
├── setup/                      # Installation scripts
├── messages/                   # Login page messages
├── userninsyou/                # User authentication
├── ssl_mente/                  # Maintenance mode site (standard)
├── ssl_mente_sompo/            # Maintenance mode site (SOMPO)
├── ssl_teishi/                 # Suspended mode site (standard)
└── ssl_teishi_cc/              # Suspended mode site (CloudCare)
```

---

## Application Architecture

The codebase follows a **loose MVC pattern** without a formal PHP framework:

- **Routing**: `ssl/kanri/inc_sidemenu.php` maps `?mode=xxx` URL parameters to `inc_*.php` content files
- **Controllers**: `inc_*.php` files handle business logic and page rendering
- **Models/DAO**: `dao/` and `model/` directories; also `cls*.php` class files
- **Views**: Embedded HTML in PHP files, plus Blade templates in `views/`
- **Database**: Raw `pg_query()` calls against PostgreSQL (no ORM)
- **Config**: `config` database table stores all system settings, read via `get_config()` / `get_config_value()`
- **Multi-tenancy**: Each client site has its own database; configs in `inc_dblocal/`

---

## AI/ML Integrations

### 1. AI Care Plan Generation (AI計画書) — BETA

**Location**: `ssl/kanri/ai_planning/`

Generates AI-powered suggestions for care plans to assist caregivers.

| Component   | File                                                                                 |
| ----------- | ------------------------------------------------------------------------------------ |
| Entry point | `inc_riyousya_sijisyo_ai.php`                                                        |
| Controller  | `controller/controller.php`, `ajax_controller.php`                                   |
| Model       | `model/model_base.php`                                                               |
| Views       | `view/view_main.php`, `view_carePlan.php`, `view_careItem.php`, `view_careTejun.php` |

**How it works**:

- Calls external AI API (port 6000 for goals/services, port 6060 for care items) _(see Security Considerations below for transport concerns)_
- API URL configured via `AI_planning_account` in database config
- Endpoints: `suggest_long.json`, `suggest_short.json`, `suggest_service.json`, `suggest_item.json`
- Sends care level + keywords; receives suggested goals and care methods
- Logs AI suggestions in `ai_planning/log/` for analysis

### 2. AI Shift Scheduling (AIシフト)

**Location**: `ssl/python_1.1/AI_shift_scheduler/` (Python) + `ssl/kanri/shift_table/ai_shift_tool/` (PHP)

Automatically assigns caregivers to visits using constraint programming.

| Component          | File                                                                                 |
| ------------------ | ------------------------------------------------------------------------------------ |
| Python optimizer   | `scheduler.py`, `scheduler_app.py`, `process_request.py`, `config.py`, `precheck.py` |
| PHP bridge         | `AI_stab.php` (serializes data, calls Python via `exec()`)                           |
| Frontend JS        | `ai_shift_request.js`, `ai_shift_confirmation.js`                                    |
| Data endpoint      | `ai_shift_table_ajax_data_get.php`                                                   |
| Geodata            | `geodata.json` (travel time calculations)                                            |
| Execute assignment | `ai_shift_exec_assign.php`                                                           |

**How it works**:

- PHP serializes Helper (caregiver), User (patient), Visit, and VisitGroup data to JSON
- Python uses Google OR-Tools constraint solver to optimize assignments
- Constraints: availability, area assignments, gender, transportation, work-hour limits, travel time
- Results displayed in shift table UI with confirmation dialog
- Controlled by `ai_shift_tool` config setting

---

## Key Domain Entities (Japanese Terms)

| Japanese                | English            | Description                     |
| ----------------------- | ------------------ | ------------------------------- |
| 利用者 (riyousya)       | Patient/Client     | Care recipient                  |
| 介護者 (kaigosya)       | Caregiver/Staff    | Care worker                     |
| 指示書 (sijisyo)        | Care Instruction   | Care plan document              |
| 実績 (jisseki)          | Performance/Record | Actual services delivered       |
| シフト (shift)          | Shift              | Caregiver schedule              |
| 保険請求 (hoken seikyu) | Insurance Billing  | Long-term care insurance claims |
| 介護度 (kaigodo)        | Care Level         | Level of care needed            |
| 事業所 (jigyousyo)      | Facility/Office    | Service provider location       |

---

## Database Documentation

Extensive schema documentation exists in `document/` (200+ markdown files, Japanese). Each file documents one database table with column names, types, defaults, and descriptions. The master catalog is at `document/Care-wing_テーブル一覧 - tables.md` (~190+ tables).

---

## Local Development Setup

### Docker Compose (Recommended)

```bash
cd docker
docker-compose up -d
```

**Services**:

| Service       | Container              | Port (Host)             | Port (Internal) |
| ------------- | ---------------------- | ----------------------- | --------------- |
| PHP+Apache    | sompo-carewing-ap      | 80                      | 80              |
| PostgreSQL 14 | sompo-carewing-db      | 5433                    | 5432            |
| Redis 7       | sompo-carewing-redis   | 6380                    | 6379            |
| Mailpit       | sompo-carewing-mailpit | 8026 (Web), 1026 (SMTP) | 8025, 1025      |

**Network**: `192.168.1.0/24` subnet with static IPs.

### Database Connection

Per-site configs in `ssl/kanri/inc_dblocal/`. Each client site has its own database (e.g., `ssl02`, `ssl04`, `ssl11`, `ha10`, `wise00`).

---

## Testing

```bash
# PHPUnit tests (configured in ci/phpunit.xml)
phpunit ssl/tests
```

CI pipeline defined in `.gitlab-ci.yml` using PHP 8.3 image with PostgreSQL 14.

---

## Lint & Type Check

No formal linting or type checking is configured. Code follows existing conventions:

- Procedural PHP style
- Raw SQL queries (pg_query)
- jQuery for frontend interactivity
- Japanese comments throughout

---

## AI Security Considerations

When working with AI features in this project, keep these security points in mind:

1. **Data Privacy (個人情報保護法/APPI)**: Patient data is highly sensitive. Never send personally identifiable information (PII) to external AI services without proper anonymization.

2. **API Transport Security**: The AI planning API currently uses HTTP. All AI API calls should use HTTPS/TLS encryption in production.

3. **Access Control**: AI features must respect the existing permission system. Verify user authorization before allowing AI suggestion requests.

4. **Human Review**: AI-generated care plans are suggestions only. They must be reviewed and approved by qualified caregivers before being used.

5. **Logging & Audit Trail**: AI suggestion logs exist in `ai_planning/log/`. Expand logging for compliance with healthcare regulations.

6. **Input Validation**: Sanitize all data before sending to AI APIs. Validate responses before displaying to users.

7. **Data Residency**: Be aware of where external AI APIs are hosted. Patient data may have residency requirements under Japanese law.

8. **Model Reliability**: AI outputs can be incorrect. Always display confidence levels and allow manual override.

---

## Common Patterns & Conventions

- **File naming**: `inc_*.php` for controllers/includes, `cls*.php` for classes
- **Mode routing**: URL parameter `?mode=xxx` maps to content files via `inc_sidemenu.php`
- **Database access**: Direct `pg_query()` calls; config stored in `config` table
- **AJAX**: Handled via `logic_lib/` and dedicated `*_ajax.php` files
- **PDF generation**: mPDF and wkhtmltopdf via `print_center/`
- **Multi-variant**: Code supports multiple client variants (standard, CloudCare, SOMPO, Orix) via conditional logic and separate configs

---

## Code Review Response Format

When performing code reviews, use the following format for every issue found.

### Issue <number>

**Severity:**
- Critical | High | Medium | Low

**Category:**
- Bug | Security | Performance | Code Quality | Formatting

**File:**
`path/to/file.php`

**Before:**
```php
// Original code
```

**Current (Broken):**
```php
// Modified code
```

**Problem:**
- Explain exactly what is wrong.
- Describe when the bug occurs.
- Explain the impact.

**Fix:**
```php
// Correct implementation
```

**Reason:**
- Explain why the fix works.
- Mention any edge cases or behavioral differences if relevant.

---

If no code issues are found, respond with:

✅ No code issues found.

At the end of the review, output a summary line:

- PASS
or
- FAIL
  - `<file>`: <reason>
