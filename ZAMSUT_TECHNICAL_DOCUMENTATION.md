# ZAMSUT Online Student Election System
## Technical Documentation & Handover Guide

**Document Version:** 1.0  
**Date:** June 2026  
**Institution:** Zamfara State University of Science and Technology (ZAMSUT)  
**System:** Online Student Election & Voting Platform

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Administrator Credentials](#2-administrator-credentials)
3. [Test Student Account](#3-test-student-account)
4. [Deployment Information](#4-deployment-information)
5. [Installation Guide](#5-installation-guide)
6. [Deployment Guide](#6-deployment-guide)
7. [Database Schema](#7-database-schema)
8. [Backup & Recovery Procedures](#8-backup--recovery-procedures)
9. [System Features Verification](#9-system-features-verification)
10. [Troubleshooting](#10-troubleshooting)

---

## 1. System Overview

The ZAMSUT Online Election System is a full-stack web application for conducting student union government (SUG) elections. It provides:

- Secure student authentication using admission numbers
- Forced password change on first login
- One-student-one-vote enforcement per election position
- Real-time vote monitoring for administrators
- Access control — only pre-registered students may vote
- Complete audit trail of all system activity
- CSV bulk student import
- Results publication workflow

### Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React 19 + Vite 7 + Wouter (routing) + TanStack Query |
| UI Components | Shadcn UI + Tailwind CSS |
| Backend | Node.js 24 + Express 5 |
| Database | PostgreSQL (Drizzle ORM) |
| API Contract | OpenAPI 3.0 + Orval codegen |
| Validation | Zod |
| Session | In-memory sessions (8-hour TTL, Bearer token + cookie) |

---

## 2. Administrator Credentials

| Field | Value |
|---|---|
| **Login URL** | `/admin/login` |
| **Username (Admin ID)** | `admin` |
| **Password** | `Admin@2024` |
| **Role** | System Administrator |

### How to Change the Admin Password

Currently, admin password changes must be done via a database update (no self-service UI for admin password change, as admin credentials are managed server-side):

```sql
-- Run this SQL on the production database.
-- Replace 'NewSecurePassword' with your chosen password.
-- The salt must remain: zamsut_election_salt_2024

UPDATE admins
SET password_hash = encode(
  digest('NewSecurePassword' || 'zamsut_election_salt_2024', 'sha256'), 'hex'
)
WHERE username = 'admin';
```

**IMPORTANT:** The password hashing formula is:
```
SHA256(password + "zamsut_election_salt_2024")
```

To generate the hash from a terminal with Node.js:
```js
const { createHash } = require('crypto');
const hash = createHash('sha256')
  .update('YourNewPassword' + 'zamsut_election_salt_2024')
  .digest('hex');
console.log(hash);
```

---

## 3. Test Student Account

Use the following account for full end-to-end testing:

| Field | Value |
|---|---|
| **Admission Number** | `2210406070` |
| **Name** | Shamsuddeen Yahuza Maihaja |
| **Department** | Computer Science |
| **Initial Password** | `2210406070` (same as admission number) |
| **Login URL** | `/login` |

### Test Scenarios

1. **Login test:** Go to `/login`, enter `2210406070` / `2210406070` — should redirect to change-password page.
2. **Password change:** Enter current password `2210406070`, set new password (min 6 chars) — should redirect to dashboard.
3. **Vote casting:** Go to dashboard → click "Proceed to Vote" → select candidates → confirm → vote is recorded.
4. **Duplicate vote prevention:** Attempt to vote again — system returns "VOTE ALREADY CAST" error.
5. **Access denial:** Try logging in with `9999999999` (not in the system) — system returns "ACCESS DENIED — Not Authorized For This Election."

---

## 4. Deployment Information

### Live Preview (Development)

The application runs as two services routed through Replit's shared proxy:

| Service | Internal Port | Access Path |
|---|---|---|
| Frontend (Vite/React) | auto-assigned | `/` (root) |
| API Server (Express) | `8080` | `/api/*` |

### Publishing to Production

To deploy publicly on Replit:

1. In the Replit workspace, click the **Deploy** button (top right).
2. Select **Reserved VM** or **Autoscale** deployment type.
3. Confirm environment variables are set (`DATABASE_URL`, `SESSION_SECRET`, `PORT`).
4. The system will be available at `https://<your-repl-name>.replit.app`.

### Environment Variables Required

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string (set automatically by Replit) |
| `SESSION_SECRET` | Secret for session signing (already configured in Replit Secrets) |
| `PORT` | Port for API server (set automatically per workflow) |
| `NODE_ENV` | `production` for deployed builds |

### Hosting Platform

- **Platform:** Replit (replit.com)
- **Database:** Replit-managed PostgreSQL
- **Region:** Auto (Replit selects nearest region)
- **SSL:** Automatically provisioned by Replit on `.replit.app` domains

---

## 5. Installation Guide

### Prerequisites

- Node.js 20+ (Node.js 24 recommended)
- pnpm 10+
- PostgreSQL 14+

### Steps to Install on a New Server

```bash
# 1. Clone or extract the project
git clone <repository-url>   # or extract zamsut-election-backup.tar.gz
cd zamsut-election

# 2. Install dependencies
pnpm install

# 3. Set environment variables
export DATABASE_URL="postgresql://user:password@host:5432/dbname"
export SESSION_SECRET="your-random-secret-here"

# 4. Push database schema
pnpm --filter @workspace/db run push

# 5. Seed initial data (run once)
# Use the SQL in the Seeding section below

# 6. Start the API server (in a terminal / pm2)
pnpm --filter @workspace/api-server run dev

# 7. Build and serve the frontend
pnpm --filter @workspace/zamsut-election run build
# Then serve the dist/ folder with nginx or a static host
```

### Seeding Initial Data

After pushing the schema, run these in order (or restore from the provided `zamsut-election-db.sql`):

```sql
-- 1. Admin account (password: Admin@2024)
INSERT INTO admins (username, full_name, password_hash)
VALUES ('admin', 'System Administrator',
  encode(digest('Admin@2024' || 'zamsut_election_salt_2024', 'sha256'), 'hex'));

-- 2. Default positions
INSERT INTO positions (name, description, "order") VALUES
  ('President',           'Student Union President',          1),
  ('Vice President',      'Student Union Vice President',     2),
  ('Secretary General',   'Student Union Secretary General',  3),
  ('Financial Secretary', 'Student Union Financial Secretary',4),
  ('PRO',                 'Public Relations Officer',         5);

-- 3. System settings
INSERT INTO system_settings (key, value) VALUES
  ('site_name',         'ZAMSUT Online Election System'),
  ('allow_voting',      'true'),
  ('show_results',      'false'),
  ('maintenance_mode',  'false')
ON CONFLICT (key) DO UPDATE SET value = EXCLUDED.value;

-- 4. Students: import via Admin → Students → Import CSV
--    (or run: pnpm --filter @workspace/api-server run dev, then POST /api/students/import)
```

---

## 6. Deployment Guide

### Running in Production with PM2

```bash
# Install PM2
npm install -g pm2

# Build the API server
pnpm --filter @workspace/api-server run build

# Start with PM2
pm2 start artifacts/api-server/dist/index.mjs --name "zamsut-api" \
  --env production \
  -e PORT=8080

# Build and serve the frontend with nginx
pnpm --filter @workspace/zamsut-election run build
# Copy artifacts/zamsut-election/dist/ to your nginx web root
```

### Nginx Configuration (example)

```nginx
server {
    listen 80;
    server_name election.zamsut.edu.ng;

    # Frontend (React SPA)
    location / {
        root /var/www/zamsut-election/dist;
        try_files $uri $uri/ /index.html;
    }

    # API Server (Express)
    location /api/ {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

### Election Workflow (Step-by-Step for Admin)

1. **Import Students:** Admin → Students → Import CSV (upload list of eligible voters)
2. **Add Positions:** Admin → Positions (or use pre-seeded ones)
3. **Add Candidates:** Admin → Candidates → Add Candidate (assign each to a position and election)
4. **Create Election:** Admin → Elections → New Election
5. **Activate Election:** Click **Activate** — students can now vote
6. **Monitor:** Admin → Live Monitor (real-time turnout)
7. **Close Election:** Click **Close** when voting period ends
8. **Review Results:** Admin → Elections → Results (admin sees immediately)
9. **Publish Results:** Click **Publish Results** — students can now see results at `/results/:id`

---

## 7. Database Schema

### Table: `students`

| Column | Type | Description |
|---|---|---|
| id | SERIAL PRIMARY KEY | Auto-increment ID |
| admission_number | VARCHAR UNIQUE NOT NULL | Student's admission number (used as login) |
| full_name | VARCHAR NOT NULL | Student's full name |
| department | VARCHAR | Department name |
| password_hash | TEXT NOT NULL | SHA-256 hash of password+salt |
| password_changed | BOOLEAN DEFAULT FALSE | Whether student changed default password |
| has_voted | BOOLEAN DEFAULT FALSE | Whether student has voted in current election |
| status | VARCHAR DEFAULT 'active' | 'active' or 'suspended' |
| created_at | TIMESTAMPTZ | Record creation timestamp |

### Table: `admins`

| Column | Type | Description |
|---|---|---|
| id | SERIAL PRIMARY KEY | Auto-increment ID |
| username | VARCHAR UNIQUE NOT NULL | Admin username |
| full_name | VARCHAR NOT NULL | Admin display name |
| password_hash | TEXT NOT NULL | SHA-256 hash of password+salt |
| created_at | TIMESTAMPTZ | Record creation timestamp |

### Table: `elections`

| Column | Type | Description |
|---|---|---|
| id | SERIAL PRIMARY KEY | Auto-increment ID |
| title | VARCHAR NOT NULL | Election title |
| description | TEXT | Election description |
| status | VARCHAR | 'draft', 'active', 'closed', 'results_published' |
| start_date | TIMESTAMPTZ | When voting opens |
| end_date | TIMESTAMPTZ | When voting closes |
| total_votes | INTEGER DEFAULT 0 | Total votes cast |
| total_eligible | INTEGER DEFAULT 0 | Total eligible voters |
| created_at | TIMESTAMPTZ | Record creation timestamp |

### Table: `positions`

| Column | Type | Description |
|---|---|---|
| id | SERIAL PRIMARY KEY | Auto-increment ID |
| name | VARCHAR NOT NULL | Position name (e.g. "President") |
| description | TEXT | Position description |
| order | INTEGER DEFAULT 0 | Display order |
| created_at | TIMESTAMPTZ | Record creation timestamp |

### Table: `candidates`

| Column | Type | Description |
|---|---|---|
| id | SERIAL PRIMARY KEY | Auto-increment ID |
| full_name | VARCHAR NOT NULL | Candidate's full name |
| department | VARCHAR | Candidate's department |
| position_id | INTEGER FK → positions | Which position they're contesting |
| election_id | INTEGER FK → elections | Which election |
| manifesto | TEXT | Candidate's manifesto/statement |
| photo_url | TEXT | Candidate photo URL |
| vote_count | INTEGER DEFAULT 0 | Running vote count |
| created_at | TIMESTAMPTZ | Record creation timestamp |

### Table: `votes`

| Column | Type | Description |
|---|---|---|
| id | SERIAL PRIMARY KEY | Auto-increment ID |
| student_id | INTEGER FK → students | Who voted |
| election_id | INTEGER FK → elections | Which election |
| candidate_id | INTEGER FK → candidates | Voted for |
| position_id | INTEGER FK → positions | For which position |
| casted_at | TIMESTAMPTZ | When vote was cast |

**Unique constraint:** `(student_id, election_id, position_id)` — prevents duplicate votes per position.

### Table: `audit_logs`

| Column | Type | Description |
|---|---|---|
| id | SERIAL PRIMARY KEY | Auto-increment ID |
| user_id | INTEGER | User who performed the action |
| user_type | VARCHAR | 'student' or 'admin' |
| user_name | VARCHAR | Display name for the log |
| action | VARCHAR | Action code (e.g. LOGIN_SUCCESS, VOTE_CAST) |
| details | TEXT | Human-readable detail |
| ip_address | VARCHAR | Client IP address |
| created_at | TIMESTAMPTZ | When the event occurred |

### Table: `system_settings`

| Column | Type | Description |
|---|---|---|
| id | SERIAL PRIMARY KEY | Auto-increment ID |
| key | VARCHAR UNIQUE NOT NULL | Setting key |
| value | TEXT | Setting value |
| updated_at | TIMESTAMPTZ | Last update timestamp |

---

## 8. Backup & Recovery Procedures

### Creating a Database Backup

```bash
# Using pg_dump (run on the server where PostgreSQL is accessible)
pg_dump "$DATABASE_URL" \
  --no-owner --no-acl \
  --clean --if-exists \
  -f zamsut-election-db-$(date +%Y%m%d).sql

# Recommended: Schedule daily backups with cron
# Add to crontab (crontab -e):
0 2 * * * pg_dump "$DATABASE_URL" --no-owner --no-acl --clean --if-exists \
  -f /backups/zamsut-$(date +\%Y\%m\%d).sql
```

### Restoring from Backup

```bash
# Restore from a .sql backup file
psql "$DATABASE_URL" < zamsut-election-db-20260622.sql

# After restoring, restart the API server
# The schema and all data will be restored
```

### Source Code Backup

The project uses git for version control. To create a source backup:

```bash
# Create a source archive
tar -czf zamsut-source-$(date +%Y%m%d).tar.gz \
  --exclude='*/node_modules' \
  --exclude='.git' \
  --exclude='*/dist' \
  .
```

### Recovery Checklist

1. Restore database from latest `.sql` backup
2. Ensure `DATABASE_URL` environment variable points to restored database
3. Run `pnpm --filter @workspace/db run push` to verify schema is current
4. Restart API server workflow
5. Verify `/api/healthz` returns `{"status":"ok"}`
6. Test admin login at `/admin/login`

---

## 9. System Features Verification

### A. Student Login

1. Open the application in a browser
2. Navigate to `/login`
3. Enter admission number: `2210406070`
4. Enter password: `2210406070` (first-time: same as admission number)
5. **Expected:** Redirect to `/change-password` page

### B. Forced Password Change on First Login

1. After logging in with default password (step A above)
2. You are automatically redirected to `/change-password`
3. Enter current password: `2210406070`
4. Enter new password (minimum 6 characters): e.g. `Test@123`
5. Confirm new password: `Test@123`
6. Click "Change Password"
7. **Expected:** Redirect to student dashboard — `passwordChanged` is now `true` in the database

### C. CSV Student Import (Admin)

1. Log in to admin portal at `/admin/login` with `admin` / `Admin@2024`
2. Navigate to **Students → Import CSV**
3. Paste the following CSV:
   ```
   admission_number,full_name,department
   TEST001,Test Student One,Computer Science
   TEST002,Test Student Two,Computer Science
   ```
4. Click **Preview Rows** to verify the data before committing
5. Click **Import Students**
6. **Expected:** "Import complete: 2 imported, 0 skipped" message; students appear in the Students table

### D. Vote Casting

1. **First:** Activate the election — Admin → Elections → Click **Activate** on the draft election
2. Log in as a student (e.g. admission number `2210406028` / password `2210406028`)
3. Complete the forced password change
4. On the dashboard, click **Proceed to Vote**
5. Select one candidate for each of the 5 positions (President, VP, Secretary General, Financial Secretary, PRO)
6. Click **Review & Confirm Vote**
7. Review selections and click **Submit Final Vote**
8. **Expected:** "Vote Successfully Cast" confirmation screen

### E. Duplicate Vote Prevention

1. After casting a vote (step D), click the browser back button or navigate to `/vote/1`
2. **Expected:** Page shows "Your vote has been recorded" — no re-vote option presented
3. Alternatively, the API returns `{"error":"VOTE_ALREADY_CAST","code":"ALREADY_VOTED"}` for any duplicate vote attempt
4. The unique database constraint `(student_id, election_id, position_id)` enforces this at the database level

### F. Access Denial for Unauthorized Admission Numbers

1. Navigate to `/login`
2. Enter an admission number NOT in the system, e.g. `9999999999`
3. Enter any password
4. **Expected:** Error message: "ACCESS DENIED — Admission Number Not Authorized For This Election."
5. The API returns HTTP 403 with `{"error":"ACCESS_DENIED","code":"NOT_AUTHORIZED"}`

Only students whose admission numbers were imported into the system (via CSV import or manual entry) are permitted to log in and vote.

---

## 10. Troubleshooting

### API Server Not Responding

```bash
# Check if the API server is running
curl http://localhost:80/api/healthz
# Expected: {"status":"ok"}

# If not: restart the workflow in Replit
# OR run manually:
pnpm --filter @workspace/api-server run dev
```

### Database Connection Errors

- Ensure `DATABASE_URL` is set and the Postgres service is running
- In Replit: the database is managed automatically — check the "Database" tab in the sidebar

### Login Not Working

- Verify the student/admin exists in the database
- Verify the password hash is correct (default = admission number hashed with the salt)
- Check audit logs at Admin → Audit Logs for failed login events

### Votes Not Being Recorded

- Verify the election status is `active` (not `draft` or `closed`)
- Check that the candidate's `election_id` and `position_id` match the vote request
- Check audit logs for `VOTE_CAST` events

### Reset a Student Password (Admin)

Admin → Students → click the reset icon (↺) next to any student.  
This resets their password back to their admission number and sets `password_changed = false`.

---

## API Reference Summary

All endpoints are prefixed with `/api/`:

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/auth/login` | None | Login (student or admin) |
| POST | `/auth/logout` | Any | Logout |
| GET | `/auth/me` | Any | Get current user |
| POST | `/auth/change-password` | Student | Change password |
| GET | `/students` | Admin | List students |
| POST | `/students` | Admin | Create student |
| POST | `/students/import` | Admin | Bulk import CSV |
| PATCH | `/students/:id` | Admin | Update student |
| DELETE | `/students/:id` | Admin | Delete student |
| POST | `/students/:id/reset-password` | Admin | Reset to default password |
| GET | `/positions` | Any | List positions |
| POST | `/positions` | Admin | Create position |
| GET | `/candidates` | Any | List candidates |
| POST | `/candidates` | Admin | Add candidate |
| GET | `/elections` | Any | List elections |
| POST | `/elections` | Admin | Create election |
| PATCH | `/elections/:id` | Admin | Update election (incl. status) |
| POST | `/elections/:id/publish-results` | Admin | Publish results |
| POST | `/votes` | Student | Cast a vote |
| GET | `/votes/status/:electionId` | Student | Get own voting status |
| GET | `/votes/monitor` | Any Auth | Live vote monitor |
| GET | `/results/:electionId` | Any Auth | Get election results |
| GET | `/system/dashboard` | Admin | Admin dashboard stats |
| GET | `/system/settings` | Admin | Get system settings |
| PATCH | `/system/settings` | Admin | Update settings |
| GET | `/system/export` | Admin | Export CSV data |
| GET | `/audit` | Admin | Audit logs |

---

*End of Technical Documentation*  
*ZAMSUT Online Election System — Developed June 2026*
