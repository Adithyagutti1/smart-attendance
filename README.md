# AttendEase - Smart Attendance System

A modern attendance management system for educational institutions. Track attendance with manual marking and QR code scanning. Built for admins, teachers, and students.

## Tech Stack

- **Frontend:** React 19, React Router 7, Tailwind CSS, Radix UI
- **Backend:** Hono on Cloudflare Workers
- **Database:** Cloudflare D1 (SQLite)
- **Auth:** Session cookies (httpOnly)

## Features

- **Admin** – Overview dashboard, user/class/session management, reports, notifications
- **Teacher** – View classes, take attendance (manual marking), QR attendance (coming soon), reports
- **Student** – View schedule, attendance by subject, scan QR (coming soon), reports

## Getting Started

### Prerequisites

- Node.js 18+
- npm

### Run Locally

1. **Install dependencies**

   ```bash
   npm install
   ```

2. **Create the database (first time only)**  
   Apply D1 migrations so the `users` and related tables exist. Without this step, login and API calls will fail with a network/database error.

   ```bash
   npx wrangler d1 migrations apply 019ccc0d-c79f-7043-9de7-e8b23c0759b7 --local
   ```

   When prompted, confirm with **yes**.

3. **Start the dev server**

   ```bash
   npm run dev
   ```

4. **Use the app**
   - Open **http://localhost:5173** in your browser
   - Click **Seed Demo Data** on the login page (first time only)
   - Sign in with demo credentials:

| Role    | College ID | Password   |
|---------|------------|------------|
| Admin   | ADM001     | password123 |
| Teacher | TCH001     | password123 |
| Student | STU001     | password123 |

## Project Structure

```
src/
├── react-app/     # Frontend (React)
│   ├── components/
│   ├── hooks/
│   ├── lib/
│   └── pages/
├── worker/        # Backend (Hono API)
└── shared/        # Shared types
migrations/        # D1 database schema (run with wrangler)
```

## Demo Data

The seed creates demo users, classes, and enrollments. Prof. Sharma (TCH001) teaches CS classes; Prof. Kumar (TCH002) teaches EC-202. Students STU001–STU005 are enrolled in CS-401 and EC-202.

