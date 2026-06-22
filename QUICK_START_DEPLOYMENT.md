# ZAMSUT Election System - Quick Start Deployment

> **Goal:** Get a live, working election system in your browser in under 30 minutes.

---

## 🎯 What You'll Get

After following this guide, you'll have:
- ✅ Live frontend at a public URL (click to open in Chrome)
- ✅ Working backend API
- ✅ Live PostgreSQL database
- ✅ Admin login ready
- ✅ Test student account ready
- ✅ Election running and ready to vote

---

## ⏱️ Step 1: Create Accounts (5 minutes)

### A. Neon PostgreSQL (Database)
1. Go to **https://neon.tech/signup**
2. Click **Sign up with GitHub** (easiest)
3. Authorize and complete signup
4. ✅ You now have a free database

### B. Render (Backend)
1. Go to **https://render.com**
2. Click **Get Started Free**
3. Choose **Sign up with GitHub**
4. Authorize and complete signup
5. ✅ You now have backend hosting

### C. Vercel (Frontend)
1. Go to **https://vercel.com/signup**
2. Click **Continue with GitHub**
3. Authorize and complete signup
4. ✅ You now have frontend hosting

---

## ⏱️ Step 2: Set Up Database (5 minutes)

### In Neon Dashboard:

1. **Create a New Project**
   - Click **New Project**
   - Name: `zamsut-election`
   - Database: `zamsut_db`
   - Click **Create project**

2. **Go to SQL Editor**
   - Click the **SQL Editor** tab (on the left)
   - Copy and paste this entire SQL block:

```sql
-- Create all tables
CREATE TABLE IF NOT EXISTS admins (
    id SERIAL PRIMARY KEY,
    username VARCHAR UNIQUE NOT NULL,
    full_name VARCHAR NOT NULL,
    password_hash TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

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

CREATE TABLE IF NOT EXISTS positions (
    id SERIAL PRIMARY KEY,
    name VARCHAR NOT NULL,
    description TEXT,
    "order" INTEGER DEFAULT 0,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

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

CREATE TABLE IF NOT EXISTS votes (
    id SERIAL PRIMARY KEY,
    student_id INTEGER REFERENCES students(id),
    election_id INTEGER REFERENCES elections(id),
    candidate_id INTEGER REFERENCES candidates(id),
    position_id INTEGER REFERENCES positions(id),
    casted_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(student_id, election_id, position_id)
);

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

CREATE TABLE IF NOT EXISTS system_settings (
    id SERIAL PRIMARY KEY,
    key VARCHAR UNIQUE NOT NULL,
    value TEXT,
    updated_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

-- Insert admin account
INSERT INTO admins (username, full_name, password_hash) VALUES
  ('admin', 'System Administrator',
   encode(digest('Admin@2024' || 'zamsut_election_salt_2024', 'sha256'), 'hex'))
ON CONFLICT (username) DO NOTHING;

-- Insert positions
INSERT INTO positions (name, description, "order") VALUES
  ('President', 'Student Union President', 1),
  ('Vice President', 'Student Union Vice President', 2),
  ('Secretary General', 'Student Union Secretary General', 3),
  ('Financial Secretary', 'Student Union Financial Secretary', 4),
  ('PRO', 'Public Relations Officer', 5)
ON CONFLICT DO NOTHING;

-- Insert system settings
INSERT INTO system_settings (key, value) VALUES
  ('site_name', 'ZAMSUT Online Election System'),
  ('allow_voting', 'true'),
  ('show_results', 'false'),
  ('maintenance_mode', 'false')
ON CONFLICT (key) DO UPDATE SET value = EXCLUDED.value;

-- Insert test student
INSERT INTO students (admission_number, full_name, department, password_hash, password_changed) VALUES
  ('2210406070', 'Shamsuddeen Yahuza Maihaja', 'Computer Science',
   encode(digest('2210406070' || 'zamsut_election_salt_2024', 'sha256'), 'hex'), false)
ON CONFLICT (admission_number) DO NOTHING;
```

3. **Execute the SQL**
   - Click the **Execute** button (or Ctrl+Enter)
   - Wait for success message ✅

4. **Get Your Connection String**
   - Click **Connection Details** (bottom left)
   - Copy the **Connection string** that looks like:
     ```
     postgresql://username:password@ep-xxxxx.neon.tech/zamsut_db?sslmode=require
     ```
   - **SAVE THIS** — you need it in 5 minutes

---

## ⏱️ Step 3: Deploy Backend (10 minutes)

### On Render:

1. **Create a New Web Service**
   - Click **New +** → **Web Service**
   - Select your GitHub repo: `manbross/zamsut-election-system`
   - **Name:** `zamsut-api`

2. **Configure Build & Start**
   - **Environment:** `Node`
   - **Build Command:**
     ```bash
     npm install -g pnpm && pnpm install && pnpm --filter @workspace/api-server run build
     ```
   - **Start Command:**
     ```bash
     pnpm --filter @workspace/api-server run start
     ```
   - **Plan:** `Free` (has limitations but works)

3. **Add Environment Variables**
   - Click **Environment**
   - Click **Add Environment Variable**
   - Add these **exactly**:

   | Key | Value |
   |---|---|
   | `DATABASE_URL` | Paste your Neon connection string from Step 2 |
   | `SESSION_SECRET` | `zamsut-election-session-secret-2024` |
   | `NODE_ENV` | `production` |

4. **Deploy**
   - Click **Create Web Service**
   - Wait for deployment (5-7 minutes)
   - You'll see a URL like: `https://zamsut-api.onrender.com`
   - **SAVE THIS URL** — you need it in the next step

5. **Test Backend**
   - Copy the URL (e.g., `https://zamsut-api.onrender.com`)
   - In your browser, go to:
     ```
     https://zamsut-api.onrender.com/api/healthz
     ```
   - Should show: `{"status":"ok"}`
   - ✅ Backend is working!

---

## ⏱️ Step 4: Deploy Frontend (10 minutes)

### On Vercel:

1. **Import Project**
   - Go to **https://vercel.com/new**
   - Click **Import Git Repository**
   - Select: `manbross/zamsut-election-system`

2. **Configure Project**
   - **Framework Preset:** `Vite`
   - **Build Command:** `pnpm --filter @workspace/zamsut-election run build`
   - **Output Directory:** `artifacts/zamsut-election/dist`
   - **Install Command:** `npm install -g pnpm && pnpm install`

3. **Add Environment Variables**
   - Under **Environment Variables**, add:

   | Key | Value |
   |---|---|
   | `VITE_API_BASE_URL` | Your Render URL + `/api` |

   Example:
   ```
   VITE_API_BASE_URL=https://zamsut-api.onrender.com/api
   ```

4. **Deploy**
   - Click **Deploy**
   - Wait for deployment (3-5 minutes)
   - You'll get a URL like: `https://zamsut-election.vercel.app`
   - **THIS IS YOUR LIVE SYSTEM!** 🎉

---

## ✅ Step 5: Verify Everything Works (2 minutes)

### Test 1: Open Frontend
1. Go to your Vercel URL in Chrome
2. You should see the ZAMSUT login page
3. ✅ Frontend works!

### Test 2: Admin Login
1. Click on the admin login button (if visible) or go to `/admin/login`
2. Enter:
   - **Username:** `admin`
   - **Password:** `Admin@2024`
3. ✅ You should see the admin dashboard!

### Test 3: Create an Election
1. In admin dashboard, go to **Elections** → **Create New Election**
2. Fill in:
   - **Title:** `2024 SUG Election`
   - **Description:** `Student Union Government Election`
   - Click **Create**
3. ✅ Election created!

### Test 4: Activate Election
1. Find your election in the list
2. Click **Activate** button
3. ✅ Election is now active!

### Test 5: Student Login & Vote
1. In a new browser tab, go to your Vercel URL
2. Go to `/login` (student login)
3. Enter:
   - **Admission Number:** `2210406070`
   - **Password:** `2210406070`
4. You'll be asked to change password
5. Enter a new password and confirm
6. ✅ You're logged in as a student!
7. Click **Proceed to Vote**
8. Select one candidate for each position
9. Click **Submit Vote**
10. ✅ Vote recorded!

---

## 🔗 YOUR LIVE ELECTION SYSTEM LINKS

After deployment, you'll have these links:

### **🎓 STUDENT VOTING LINK**
```
https://YOUR-VERCEL-URL/login
```
**Share this with students to vote**

---

### **👨‍💼 ADMIN DASHBOARD LINK**
```
https://YOUR-VERCEL-URL/admin/login
```
**Use this to manage the election**

---

### **📊 RESULTS LINK** (after publishing)
```
https://YOUR-VERCEL-URL/results/1
```
**Show live results to everyone**

---

## 📋 Default Credentials

### Admin Account
- **URL:** `https://YOUR-VERCEL-URL/admin/login`
- **Username:** `admin`
- **Password:** `Admin@2024`

### Test Student Account
- **URL:** `https://YOUR-VERCEL-URL/login`
- **Admission Number:** `2210406070`
- **Password:** `2210406070` (will prompt to change on first login)

---

## 🚨 Troubleshooting

### White screen on Vercel
- **Solution:** Clear browser cache (Ctrl+Shift+Delete), then refresh
- Go back to Vercel dashboard and check build logs

### "Cannot connect to API"
- **Solution:** Make sure `VITE_API_BASE_URL` in Vercel settings matches your Render URL exactly
- Redeploy Vercel after fixing the variable

### Backend not responding
- Go to Render dashboard
- Check service logs for errors
- Make sure `DATABASE_URL` and `SESSION_SECRET` are set
- Click **Manual Deploy** to restart

### Database errors
- Go to Neon dashboard
- Open SQL Editor
- Run: `SELECT 1;`
- If it works, database is connected

---

## 📱 To Open in Chrome

1. Copy your Vercel URL: `https://your-project.vercel.app`
2. Paste into Chrome address bar
3. Press Enter
4. **You're in!** 🎉

---

## ✅ Final Checklist

- [ ] Neon database created and seeded
- [ ] Render backend deployed and health check passing
- [ ] Vercel frontend deployed
- [ ] Can open Vercel URL in Chrome
- [ ] Admin login works
- [ ] Student login works
- [ ] Can create election
- [ ] Can activate election
- [ ] Can cast vote as student
- [ ] Results display correctly

---

## 🎯 You're Done!

Your ZAMSUT Election System is now **LIVE** and ready to use.

**Bookmark these URLs:**
1. **Students:** `https://your-project.vercel.app/login`
2. **Admin:** `https://your-project.vercel.app/admin/login`
3. **Results:** `https://your-project.vercel.app/results/1`

Share the student link with your institution! 🚀
