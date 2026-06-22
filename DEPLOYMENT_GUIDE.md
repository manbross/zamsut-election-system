# ZAMSUT Election System - Production Deployment Guide

**Date:** June 2026  
**Target:** Production deployment to Vercel (Frontend) + Render (Backend) + Neon PostgreSQL

---

## Table of Contents

1. [Pre-Deployment Checklist](#1-pre-deployment-checklist)
2. [Database Setup (Neon PostgreSQL)](#2-database-setup-neon-postgresql)
3. [Backend Deployment (Render)](#3-backend-deployment-render)
4. [Frontend Deployment (Vercel)](#4-frontend-deployment-vercel)
5. [Environment Variables Configuration](#5-environment-variables-configuration)
6. [Post-Deployment Verification](#6-post-deployment-verification)
7. [Troubleshooting](#7-troubleshooting)

---

## 1. Pre-Deployment Checklist

- [ ] GitHub repository is public and accessible
- [ ] Extract the backup tarball: `zamsut-election-backup (1).tar.gz`
- [ ] Verify all source code is in the repository root or extracted properly
- [ ] Node.js 20+ installed locally for testing
- [ ] Create accounts on: Neon, Render, Vercel
- [ ] Generate strong random secrets for `SESSION_SECRET`

### Extract Backup (if needed)

```bash
tar -xzf "zamsut-election-backup (1).tar.gz"
# Contents will be extracted to the current directory
# Merge/move to the correct repository structure
```

---

## 2. Database Setup (Neon PostgreSQL)

### Step 1: Create Neon Account and Project

1. Go to **https://neon.tech**
2. Sign up with GitHub (recommended for easy integration)
3. Create a new project:
   - **Name:** `zamsut-election` (or similar)
   - **Database name:** `zamsut_db`
   - **Region:** Select closest to your users
4. **Important:** Note the connection string format:
   ```
   postgresql://username:password@region.neon.tech/zamsut_db?sslmode=require
   ```

### Step 2: Create Database Role and Schema

Neon creates a default role. Use it or create a dedicated role:

1. In Neon dashboard, click **SQL Editor**
2. Connect to the default database
3. Run the following SQL to ensure schema and tables exist:

```sql
-- Create extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Create admins table
CREATE TABLE IF NOT EXISTS admins (
    id SERIAL PRIMARY KEY,
    username VARCHAR UNIQUE NOT NULL,
    full_name VARCHAR NOT NULL,
    password_hash TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

-- Create students table
CREATE TABLE IF NOT EXISTS students (
    id SERIAL PRIMARY KEY,
    admission_number VARCHAR UNIQUE NOT NULL,
    full_name VARCHAR NOT NULL,
    department VARCHAR,
    password_hash TEXT NOT NULL,
    password_changed BOOLEAN DEFAULT FALSE,
    has_voted BOOLEAN DEFAULT FALSE,
    status VARCHAR DEFAULT 'active',
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

-- Create positions table
CREATE TABLE IF NOT EXISTS positions (
    id SERIAL PRIMARY KEY,
    name VARCHAR NOT NULL,
    description TEXT,
    "order" INTEGER DEFAULT 0,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

-- Create elections table
CREATE TABLE IF NOT EXISTS elections (
    id SERIAL PRIMARY KEY,
    title VARCHAR NOT NULL,
    description TEXT,
    status VARCHAR DEFAULT 'draft',
    start_date TIMESTAMPTZ,
    end_date TIMESTAMPTZ,
    total_votes INTEGER DEFAULT 0,
    total_eligible INTEGER DEFAULT 0,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

-- Create candidates table
CREATE TABLE IF NOT EXISTS candidates (
    id SERIAL PRIMARY KEY,
    full_name VARCHAR NOT NULL,
    department VARCHAR,
    position_id INTEGER REFERENCES positions(id),
    election_id INTEGER REFERENCES elections(id),
    manifesto TEXT,
    photo_url TEXT,
    vote_count INTEGER DEFAULT 0,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

-- Create votes table
CREATE TABLE IF NOT EXISTS votes (
    id SERIAL PRIMARY KEY,
    student_id INTEGER REFERENCES students(id),
    election_id INTEGER REFERENCES elections(id),
    candidate_id INTEGER REFERENCES candidates(id),
    position_id INTEGER REFERENCES positions(id),
    casted_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(student_id, election_id, position_id)
);

-- Create audit_logs table
CREATE TABLE IF NOT EXISTS audit_logs (
    id SERIAL PRIMARY KEY,
    user_id INTEGER,
    user_type VARCHAR,
    user_name VARCHAR,
    action VARCHAR,
    details TEXT,
    ip_address VARCHAR,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

-- Create system_settings table
CREATE TABLE IF NOT EXISTS system_settings (
    id SERIAL PRIMARY KEY,
    key VARCHAR UNIQUE NOT NULL,
    value TEXT,
    updated_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

-- Seed admin account (password: Admin@2024)
INSERT INTO admins (username, full_name, password_hash)
VALUES ('admin', 'System Administrator',
  encode(digest('Admin@2024' || 'zamsut_election_salt_2024', 'sha256'), 'hex'))
ON CONFLICT (username) DO NOTHING;

-- Seed default positions
INSERT INTO positions (name, description, "order") VALUES
  ('President', 'Student Union President', 1),
  ('Vice President', 'Student Union Vice President', 2),
  ('Secretary General', 'Student Union Secretary General', 3),
  ('Financial Secretary', 'Student Union Financial Secretary', 4),
  ('PRO', 'Public Relations Officer', 5)
ON CONFLICT DO NOTHING;

-- Seed system settings
INSERT INTO system_settings (key, value) VALUES
  ('site_name', 'ZAMSUT Online Election System'),
  ('allow_voting', 'true'),
  ('show_results', 'false'),
  ('maintenance_mode', 'false')
ON CONFLICT (key) DO UPDATE SET value = EXCLUDED.value;

-- Seed test student account
INSERT INTO students (admission_number, full_name, department, password_hash, password_changed)
VALUES ('2210406070', 'Shamsuddeen Yahuza Maihaja', 'Computer Science',
  encode(digest('2210406070' || 'zamsut_election_salt_2024', 'sha256'), 'hex'), false)
ON CONFLICT (admission_number) DO NOTHING;
```

### Step 3: Verify Connection String

1. In Neon dashboard, go to **Connection Details** (usually bottom left)
2. Select **Connection string** tab
3. Copy the full connection string (with password) — looks like:
   ```
   postgresql://username:password@ep-xxxxx.neon.tech/zamsut_db?sslmode=require
   ```
4. **Keep this secure** — you'll use it as `DATABASE_URL` in the next steps

---

## 3. Backend Deployment (Render)

### Step 1: Prepare Backend for Render

Ensure your backend has proper package.json and build scripts. Typical structure:

```json
{
  "name": "zamsut-api-server",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "node --loader tsx ./src/index.ts",
    "build": "tsc && node --loader tsx ./src/index.ts",
    "start": "node ./dist/index.js"
  },
  "dependencies": {
    "express": "^5.0.0",
    "pg": "^8.11.0",
    "zod": "^3.22.0"
  }
}
```

**IMPORTANT:** Ensure your backend:
- Has a `build` script that compiles TypeScript to JavaScript
- Has a `start` script that runs the compiled output
- Reads `PORT` from environment (Render assigns `PORT` dynamically)
- Uses `DATABASE_URL` for the Neon connection

### Step 2: Create Render Web Service

1. Go to **https://render.com**
2. Sign up and connect your GitHub account
3. Click **New +** → **Web Service**
4. Select your GitHub repository: `manbross/zamsut-election-system`
5. Configure the service:
   - **Name:** `zamsut-api` (or similar)
   - **Environment:** `Node`
   - **Build Command:** `npm install -g pnpm && pnpm install && pnpm --filter @workspace/api-server run build`
   - **Start Command:** `pnpm --filter @workspace/api-server run start`
   - **Plan:** `Free` or `Standard` (Free has limitations)

### Step 3: Add Environment Variables (Render)

1. In the Render dashboard, go to your service → **Environment**
2. Add the following variables:

| Variable | Value | Notes |
|---|---|---|
| `DATABASE_URL` | `postgresql://user:pass@neon.tech/dbname` | From Neon (Step 2.3) |
| `SESSION_SECRET` | Generate random 32+ char string | Use `openssl rand -hex 32` |
| `NODE_ENV` | `production` | Critical for performance |
| `PORT` | `8080` | Render assigns this; just declare it |

3. Click **Deploy** to start the deployment

### Step 4: Monitor Deployment

- Render shows build logs in real-time
- Once deployed, you'll get a URL like: `https://zamsut-api.onrender.com`
- Test the health endpoint:
  ```bash
  curl https://zamsut-api.onrender.com/api/healthz
  # Should return: {"status":"ok"}
  ```

---

## 4. Frontend Deployment (Vercel)

### Step 1: Prepare Frontend for Vercel

Your frontend should have:

```json
{
  "name": "zamsut-election",
  "version": "1.0.0",
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^19.0.0",
    "vite": "^7.0.0"
  }
}
```

### Step 2: Create Vercel Project

1. Go to **https://vercel.com**
2. Sign up with GitHub
3. Click **Add New...** → **Project**
4. Select your GitHub repository: `manbross/zamsut-election-system`
5. Configure:
   - **Framework:** `Vite`
   - **Build Command:** `pnpm --filter @workspace/zamsut-election run build`
   - **Output Directory:** `artifacts/zamsut-election/dist` (or wherever your build outputs)
   - **Install Command:** `npm install -g pnpm && pnpm install`

### Step 3: Add Environment Variables (Vercel)

1. In Vercel dashboard, go to your project → **Settings** → **Environment Variables**
2. Add:

| Variable | Value | Notes |
|---|---|---|
| `VITE_API_BASE_URL` | `https://zamsut-api.onrender.com/api` | Render backend URL |
| `VITE_NODE_ENV` | `production` | For Vite build |

3. Click **Deploy** to trigger the build

### Step 4: Monitor Deployment

- Vercel shows build progress in real-time
- Once deployed, you get a URL like: `https://zamsut-election.vercel.app`
- Test by visiting the URL in your browser
- You should see the login page at `/login`

---

## 5. Environment Variables Configuration

### Backend (Render) - Full List

```bash
DATABASE_URL=postgresql://username:password@ep-xxxxx.neon.tech/zamsut_db?sslmode=require
SESSION_SECRET=your-random-32-char-hex-string-here
NODE_ENV=production
PORT=8080
LOG_LEVEL=info
```

### Frontend (Vercel) - Full List

```bash
VITE_API_BASE_URL=https://zamsut-api.onrender.com/api
VITE_NODE_ENV=production
VITE_SITE_NAME=ZAMSUT Online Election System
```

### Generate Strong Session Secret

```bash
# On macOS/Linux
openssl rand -hex 32

# On Windows (PowerShell)
$bytes = [System.Security.Cryptography.RNGCryptoServiceProvider]::new(); 
$bytes.GetBytes(32); 
[System.BitConverter]::ToString($bytes).Replace('-', '').ToLower()
```

---

## 6. Post-Deployment Verification

### A. Test Backend Health

```bash
curl https://zamsut-api.onrender.com/api/healthz
# Expected: {"status":"ok"}
```

### B. Test Frontend Load

1. Visit `https://zamsut-election.vercel.app`
2. You should see the ZAMSUT login page
3. Open browser DevTools (F12) → Network tab
4. Verify API calls go to Render backend URL

### C. Test Admin Login

1. Navigate to `/admin/login`
2. Enter:
   - **Username:** `admin`
   - **Password:** `Admin@2024`
3. Should successfully log in and see the admin dashboard

### D. Test Student Login

1. Navigate to `/login`
2. Enter:
   - **Admission Number:** `2210406070`
   - **Password:** `2210406070`
3. Should redirect to password change page
4. Change password and verify access to dashboard

### E. Test Vote Casting

1. As admin, create/activate an election (if not already done)
2. As student, proceed to vote
3. Select candidates and submit vote
4. Verify vote is recorded in admin monitor

---

## 7. Troubleshooting

### Frontend Not Loading

**Symptom:** White screen or CORS errors in console

**Solution:**
```bash
# Check that VITE_API_BASE_URL is correct in Vercel settings
# It should be: https://zamsut-api.onrender.com/api
# Clear browser cache and rebuild on Vercel
```

### Backend Not Responding

**Symptom:** 503 Service Unavailable or connection timeout

**Solution:**
1. Check Render logs for errors
2. Verify `DATABASE_URL` is correct (test in Neon SQL Editor)
3. Restart the service in Render dashboard
4. Check database connection limits on Neon (free plan has 20 connections)

### Database Connection Errors

**Symptom:** "ECONNREFUSED" or "FATAL: no backends"

**Solution:**
```bash
# Test the connection string locally
psql postgresql://username:password@neon.tech/dbname

# Or verify in Neon dashboard:
# 1. Go to SQL Editor
# 2. Try running a simple query: SELECT 1;
```

### Login Failures

**Symptom:** "Access Denied" for test account

**Solution:**
1. Verify student record exists:
   ```sql
   SELECT * FROM students WHERE admission_number = '2210406070';
   ```
2. Check password hash is correct (hash + salt)
3. Look at audit logs in admin panel for failed login events

### Votes Not Recording

**Symptom:** Vote submitted but not appearing in results

**Solution:**
1. Verify election status is `active` (not `draft`)
2. Check that candidates are linked to the election
3. Look at API logs in Render for errors during vote submission
4. Verify database `votes` table for the entry

---

## Deployment Checklist Summary

- [ ] Neon PostgreSQL database created and seeded
- [ ] Neon connection string saved and tested
- [ ] Render backend deployed and health check passing
- [ ] Render environment variables configured
- [ ] Vercel frontend deployed and accessible
- [ ] Vercel environment variables configured (API URL points to Render)
- [ ] Admin login works with credentials: `admin` / `Admin@2024`
- [ ] Test student login works: `2210406070` / `2210406070`
- [ ] Vote casting tested end-to-end
- [ ] HTTPS working on both Vercel and Render
- [ ] Database backups scheduled (Neon automatic, Render data persists)

---

## Next Steps

1. **Enable 2FA** on GitHub, Render, Vercel, and Neon accounts
2. **Set up monitoring** — Render and Vercel both have log aggregation
3. **Configure domain** — Point custom domain (if any) via DNS provider
4. **Schedule backups** — Neon provides automatic backups; set them to daily
5. **Document credentials** — Keep this guide and credentials secure (use 1Password, etc.)

---

*End of Deployment Guide*  
*ZAMSUT Online Election System — Deployment to Production*
