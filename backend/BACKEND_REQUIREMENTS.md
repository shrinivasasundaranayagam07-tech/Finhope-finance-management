# FINHOPE – Backend Requirements (proposed)

STATUS: The current app has NO backend. This document specifies the server for a production version with accounts and cross-device sync.

## 1. Recommended stack
| Layer | Choice |
|---|---|
| Runtime | Node.js 20 LTS |
| Framework | Express 4 |
| Database | PostgreSQL 15+ (schema in schema.sql) |
| Auth | Email and password with bcrypt, JWT access tokens (15 min) and refresh tokens |
| Validation | zod |
| Security | helmet, cors (allow-list), express-rate-limit, HTTPS only |
| Hosting | Any Node host plus managed PostgreSQL |

## 2. Software and hardware
- Server: 1 vCPU, 1 GB RAM minimum; 2 GB recommended
- Node.js 20+, PostgreSQL 15+, npm 10+
- TLS certificate (HTTPS)

## 3. REST API
All routes are under /api/v1. All except auth need Authorization: Bearer token. Every query is filtered by the logged-in user id, so users only see their own data.

| Method | Route | Purpose |
|---|---|---|
| POST | /auth/register, /auth/login, /auth/refresh, /auth/logout | Accounts and sessions |
| GET/PUT | /profile | View and update profile and settings |
| GET/POST | /transactions | List (filters: type, category, from, to, q) and create |
| PUT/DELETE | /transactions/:id | Edit and delete |
| GET/PUT/DELETE | /budgets, /budgets/:category | Monthly budgets |
| GET/POST | /goals | List and create goals |
| PUT/DELETE | /goals/:id | Edit and delete |
| POST | /goals/:id/contributions | Add money to a goal |
| GET | /dashboard/summary | Totals, health score, recent items |
| GET | /reports?from=&to=&group=month or year | Report data |
| GET | /reports/export.csv, /reports/export.pdf | Downloads |
| DELETE | /account | Delete account and all data |

## 4. Business rules (must match the frontend)
- Balance = total income minus total expenses
- Total savings = sum of goal saved amounts; saved never exceeds target
- Budget status: ok under 80 percent, warn from 80 percent, over from 100 percent of the month's spending
- Health score = savings-rate part (max 60) plus budget-discipline part (max 40)
- Amounts are positive numbers with 2 decimals; dates are ISO (YYYY-MM-DD)

## 5. Security requirements
- Passwords hashed with bcrypt (cost 12 or more); never stored or logged in plain text
- Parameterised SQL only; validate every request body
- Rate-limit login (for example 5 attempts per minute per IP)
- Private data per user; delete-account removes all rows
- Secrets in environment variables (see .env.example)
- Regular database backups

## 6. Non-functional
- API response under 300 ms for normal requests
- Consistent error format: { "error": { "code": "...", "message": "..." } }
- Automated tests for calculations and authorisation
