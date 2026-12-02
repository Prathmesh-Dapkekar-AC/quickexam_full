# QuickExam — Online Examination & Auto-Grading Platform

![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=flat&logo=mongodb&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React_18-20232A?style=flat&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat&logo=tailwind-css&logoColor=white)

A full-stack MERN online assessment and automated grading platform engineered to prevent client-side clock tampering, streamline timed evaluations, and provide real-time browser integrity auditing.

---

## Key Features

### Security & Anti-Cheating
* **Browser Integrity Auditing:** Uses **Page Visibility** and **Fullscreen APIs** to detect tab switches and fullscreen exits in real time, warn candidates, and log violation timestamps into faculty review rosters.
* **Answer Key Sanitization:** Strips correct answer indices (`select: false`) from all active student payloads so answers cannot be inspected via browser DevTools.
* **Role-Based Access Control (RBAC):** Dedicated portals and middleware guards for **Admin**, **Teacher**, and **Student** roles using JWT (`HMAC-SHA256`) and `bcrypt` password hashing.
* **API Hardening:** Protected with `Zod` schema validation, strict attempt-ownership checks, `Helmet` security headers, and `express-rate-limit`.

### Exam Engine & Fault Tolerance
* **Server-Authoritative Timers:** Computes immutable deadlines (`min(startedAt + duration, endTime)`) on the backend and rejects post-deadline mutations with `HTTP 403`.
* **Automated Cron Sweeper:** Background `node-cron` worker automatically finalizes and grades expired or abandoned attempts.
* **Debounced Auto-Save & Recovery:** Persists selections asynchronously via debounced `PATCH` requests and rehydrates attempt state across page reloads or network drops.
* **Deterministic Question Shuffling:** Randomizes question order per candidate while maintaining consistent recovery state.

### 3-Mode Automated Grading
1. **Standard Negative Marking:** Deducts a configurable fractional penalty for incorrect responses.
2. **Zero Penalty:** Standard additive scoring without negative deductions.
3. **Per-Question Custom Scoring:** Custom positive and negative marks per individual question.
* *All modes enforce a non-negative score floor (`max(0, rawScore)`).*

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18 (Vite), Tailwind CSS, Lucide React, Axios, Context API |
| **Backend** | Node.js, Express.js, Zod, node-cron |
| **Database** | MongoDB Atlas, Mongoose (Compound Indexes) |
| **Security** | JSON Web Tokens (JWT), bcryptjs, Helmet, Express Rate Limit |

---

## Project Structure

```text
quickexam/
├── backend/
│   ├── server.js              # Express entry, DB connection & cron runner
│   └── src/
│       ├── config/            # MongoDB connection setup
│       ├── controllers/       # Auth, Exam CRUD, Attempt & Grading logic
│       ├── jobs/              # node-cron sweeper for expired attempts
│       ├── middleware/        # JWT auth, RBAC & Zod validation
│       ├── models/            # User, Exam, Question, Attempt schemas
│       └── routes/            # REST API endpoints
└── frontend/
    └── src/
        ├── api/               # Centralized Axios client
        ├── components/        # Timer, QuestionPalette, ViolationToast, Roster
        ├── context/           # Auth state management
        └── pages/             # StudentDashboard, ExamRoom, ResultScorecard, TeacherDashboard


