# 🎓 ShikshaBridge

**Bridging learning gaps for every student in India's classrooms.**

ShikshaBridge is a full-stack MERN application for government and low-fee private schools (Classes 6–10). Teachers run concept-wise diagnostic quizzes, the platform detects each student's weak concepts, and students receive personalised remedial tasks and learning paths. Principals and administrators get school-level and district-level visibility.


<!-- Add 3–4 screenshots here, e.g. teacher heatmap, student result page, principal dashboard
![Teacher heatmap](docs/screenshots/teacher-heatmap.png)
-->

---

## Table of Contents

1. [Features](#-features)
2. [Tech Stack](#-tech-stack)
3. [Architecture](#-architecture)
4. [How the Recommendation Engine Works](#-how-the-recommendation-engine-works)
5. [Getting Started](#-getting-started)
6. [Demo Accounts](#-demo-accounts)
7. [Environment Variables](#-environment-variables)
8. [API Overview](#-api-overview)
9. [Security](#-security)
10. [Deployment (Vercel)](#-deployment-vercel)
11. [Roadmap](#-roadmap)

---

## ✨ Features

### Four role-based portals

| Role | What they can do |
|------|------------------|
| **Admin** | Manage schools, users, classes, subjects and concepts · Bulk-import data from CSV · Platform analytics · District rankings · Review learning resources |
| **Principal** | School-wide dashboard · Class, teacher and student drill-downs · Create classes and school users · Intervention list for struggling students · Student PDF reports |
| **Teacher** | Build, edit and publish quizzes · Bulk-add questions · Class performance and weak-concept view · Concept heatmap · Per-student detail · Answer student doubts · Upload learning resources · Alerts |
| **Student** | Attempt timed quizzes · Instant concept-wise results · Personalised recommendations · Learning paths · Progress tracking · Ask doubts · Download progress report (PDF) |

### Learning intelligence

- **Concept-wise diagnostics:** every quiz question maps to a concept, so results show *what* a student is weak at, not just a total score.
- **Rule-based recommendation engine:** turns each concept score into a mastery level and a concrete next task (see below).
- **Personalised learning paths:** a 5-step path is built for each weak concept (revise → short explanation → remedial quiz → retry diagnostic → unlock next concept).
- **Weak-concept heatmaps** for individual students and whole classes (Recharts).
- **Teacher intervention alerts:** low score, repeated failure, mastery achieved, broken streak, 7+ days inactive, and class-average drop.
- **Improvement tracking** over time for each student.

### AI-assisted features (NVIDIA NIM, `meta/llama-3.1-70b-instruct`)

- **Learning-gap analysis** after a quiz, written for the teacher dashboard.
- **AI quiz generator** that drafts questions for a chosen class, subject and concept.
- **Parent report summary** included in the downloadable PDF report.

If no `NVIDIA_API_KEY` is set, or the API call fails, the gap analysis **falls back to a rule-based summary**, so the core app works without any AI key.

### Platform features

- **Quiz validation before publishing** (checks quizzes against a set of rules).
- **Gamification:** streaks, points and badges.
- **Multilingual UI:** English, Hindi, Marathi, Tamil, Telugu, Kannada and Bengali; Hindi text fields on questions and concepts.
- **CSV bulk import** for schools, teachers, students, classes, subjects and concepts, with downloadable templates.
- **PDF progress reports** generated with PDFKit.
- **Password reset by email OTP** (6-digit code, hashed in the database, expires in 10 minutes).
- **Content resources** workflow with teacher submission and approve/reject review.
- **India-first data model:** UDISE school code, state / district / block, CBSE / ICSE / State boards.

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, React Router 6, Context API, Axios, Recharts (Create React App) |
| Backend | Node.js 18+, Express 4 |
| Database | MongoDB with Mongoose 8 |
| Auth | JWT (access + refresh tokens), bcryptjs |
| Security | Helmet, express-rate-limit, express-mongo-sanitize, express-validator |
| Files / Reports | csv-parse, Multer, PDFKit |
| Email | Nodemailer (SMTP) |
| AI | OpenAI SDK pointed at NVIDIA NIM (`integrate.api.nvidia.com`) |
| Deployment | Vercel (serverless API + static React build) |

---

## 🏗 Architecture

```
shiksha-bridge/
├── api/
│   └── index.js                 # Vercel serverless entry (re-exports the Express app)
├── backend/
│   ├── config/db.js             # Cached MongoDB connection (serverless-friendly)
│   ├── controllers/             # admin, auth, features, principal, student, teacher
│   ├── middleware/
│   │   ├── auth.js              # JWT verification + active-user check
│   │   ├── role.js              # Role-based authorisation
│   │   ├── accessControl.js     # Class / student ownership checks
│   │   └── errorHandler.js      # Central error handling + asyncHandler
│   ├── models/                  # User, School, Class/Subject/Concept, Quiz/Question,
│   │                            # Attempt/Recommendation/ProgressReport,
│   │                            # LearningPath/Doubt/ContentResource, Alert
│   ├── routes/                  # auth, admin, principal, teacher, student, features
│   ├── services/
│   │   ├── recommendationEngine.js   # Rule-based mastery + task engine
│   │   ├── learningPathService.js    # 5-step learning paths
│   │   ├── alertService.js           # Teacher intervention alerts
│   │   ├── aiService.js              # NVIDIA NIM integration + rule-based fallback
│   │   ├── quizValidatorService.js   # Pre-publish quiz validation
│   │   ├── csvImportService.js       # Bulk CSV import + templates
│   │   ├── pdfReportService.js       # PDF progress reports
│   │   ├── emailService.js           # OTP and notification emails
│   │   └── classAssignmentSyncService.js
│   ├── scripts/seed.js          # Idempotent demo data seeder
│   ├── utils/                   # pagination, validators
│   └── server.js                # App setup, middleware, routes
├── frontend/
│   └── src/
│       ├── api/axios.js         # Axios instance + interceptors
│       ├── context/             # AuthContext, LanguageContext
│       ├── components/          # common UI, Layout, AlertBell, Heatmap, LearningPathCard...
│       └── pages/               # admin/, principal/, teacher/, student/, LoginPage
├── vercel.json
└── package.json                 # Root scripts (install:all, dev, build)
```

The backend follows an MVC-style layout with a **service layer** for business logic, so controllers stay thin and the recommendation, alert and AI logic can be tested and changed on their own.

---

## 🧠 How the Recommendation Engine Works

Located in `backend/services/recommendationEngine.js`. After every quiz attempt, each concept is scored and mapped as follows:

| Concept score | Mastery level | Recommended task |
|---------------|---------------|------------------|
| below 40% | `weak` | `remedial_drill` |
| 40% – 70% | `developing` | `concept_practice` |
| above 70% | `proficient` (70–90%) / `mastered` (90%+) | `next_concept` |

Recommendations carry English and Hindi messages. Concepts scoring below 70% also trigger a **learning path**, and low scores can raise **teacher alerts**.

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18 or later
- MongoDB (local install or a MongoDB Atlas cluster)

### 1. Clone and install

```bash
git clone https://github.com/<your-username>/Shiksha-bridge.git
cd Shiksha-bridge
npm run install:all
```

### 2. Configure the backend

```bash
cd backend
cp .env.example .env
```

Edit `backend/.env` (see [Environment Variables](#-environment-variables)). At minimum set `MONGO_URI` and a strong `JWT_SECRET`.

### 3. Configure the frontend (optional)

The frontend defaults to the proxy in `package.json`. To point at a different API, copy `frontend/.env.example` to `frontend/.env.local` and set `REACT_APP_API_URL`.

### 4. Seed demo data

```bash
cd backend
npm run seed
```

The seeder is safe to re-run (it upserts, it does not delete) and refuses to run when `NODE_ENV=production`. Existing demo accounts keep their current passwords.

### 5. Run the app

From the project root, start both servers together:

```bash
npm run dev
```

Or run them separately:

```bash
# Terminal 1 – API on http://localhost:5000
cd backend && npm run dev

# Terminal 2 – React app on http://localhost:3000
cd frontend && npm start
```

Open **http://localhost:3000**. A health check is available at `http://localhost:5000/api/health`.

---

## 🔑 Demo Accounts

Created by `npm run seed`. **For local development only. Never use these credentials in production.**

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@shiksha.edu | Admin@123 |
| Principal | headteacher@shiksha.edu | Principal@123 |
| Teacher | priya.sharma@shiksha.edu | Teacher@123 |
| Student | arjun.patil@shiksha.edu | Student@123 |
| Student | meera.kulkarni@shiksha.edu | Student@123 |

---

## ⚙️ Environment Variables

`backend/.env`:

| Variable | Required | Description |
|----------|----------|-------------|
| `MONGO_URI` | Yes | MongoDB connection string |
| `JWT_SECRET` | Yes | Secret for access tokens (use 32+ random characters) |
| `JWT_REFRESH_SECRET` | Yes | Separate secret for refresh tokens |
| `JWT_EXPIRE` | No | Access-token lifetime (the server defaults to `1h` if unset) |
| `JWT_REFRESH_EXPIRE` | No | Refresh-token lifetime |
| `CORS_ORIGIN` | Yes | Allowed frontend origin(s), comma-separated |
| `PORT` | No | API port (default `5000`) |
| `NODE_ENV` | No | `development` or `production` |
| `NVIDIA_API_KEY` | No | Enables AI features; without it, rule-based fallbacks are used |
| `NVIDIA_MODEL` | No | Override the default `meta/llama-3.1-70b-instruct` |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` | No | SMTP settings for OTP emails |
| `EMAIL_FROM`, `EMAIL_FROM_NAME` | No | Sender details for emails |
| `MAX_LOGIN_ATTEMPTS`, `LOCK_TIME_MINUTES` | No | Account-lockout settings |

> If SMTP is not configured in development, the password-reset OTP is printed in the backend console instead of being emailed.

`frontend/.env.local`:

| Variable | Description |
|----------|-------------|
| `REACT_APP_API_URL` | Backend API base URL, e.g. `http://localhost:5000/api` |

---

## 📡 API Overview

All routes are under `/api`. Protected routes need an `Authorization: Bearer <token>` header.

### Auth — `/api/auth`

| Method | Endpoint | Access |
|--------|----------|--------|
| POST | `/login` | Public |
| POST | `/register` | Admin |
| POST | `/refresh-token` | Public |
| POST | `/logout` | Optional auth |
| GET | `/me` | Authenticated |
| PUT | `/profile` | Authenticated |
| PUT | `/change-password` | Authenticated |
| POST | `/forgot-password` → `/verify-otp` → `/reset-password` | Public (OTP flow) |

### Admin — `/api/admin`

Schools (`/schools`, `/schools/:id`, `/schools/:schoolId/analytics`), users (`/users`, `/users/:id`, `/users/:id/toggle-status`), classes, subjects, concepts, and `/analytics` for platform-wide stats.

### Principal — `/api/principal`

`/dashboard`, `/classes`, `/classes/:classId/performance`, `/students`, `/students/:studentId`, `/teachers`, `/interventions`, `/users` (create and update school users). Every endpoint is scoped to the principal's own school.

### Teacher — `/api/teacher`

Quizzes (create, list, edit, `PATCH /quizzes/:id/publish`, delete), questions (single and `/questions/bulk`), `/classes/:classId/performance`, `/classes/:classId/weak-concepts`, `/students/:studentId/detail`.

### Student — `/api/student`

`/dashboard`, `/quizzes`, `POST /attempts/start`, `PATCH /attempts/:id/answers`, `POST /attempts/submit`, `/attempts`, `/recommendations`, `/learning-paths`, `/progress`, `/doubts`, `/report/pdf`, `/improvement`.

### Features — `/api/features`

`POST /ai/generate-questions`, `/quizzes/:id/validate`, `/alerts`, `/heatmap/student/:id`, `/heatmap/class/:id`, `/doubts`, `/resources`, `/import/:type` (CSV) and `/import/:type/template`, `/improvement/:studentId`, `/district-rankings`, `/report/student/:studentId/pdf`.

Teacher and student routes also pass through **ownership checks** (`verifyClassAccess`, `verifyStudentAccess`), so a teacher can only see their own classes and students.

---

## 🔐 Security

- JWT authentication with expiry, refresh tokens, and token invalidation after a password change
- bcrypt password hashing
- Role-based access control (admin, principal, teacher, student) plus class and student ownership checks
- Account lockout after repeated failed logins
- Password-reset OTPs stored hashed, with expiry and an attempt counter
- Helmet security headers with a Content Security Policy
- Rate limiting: 300 requests per 15 minutes per client in production, with stricter limits on login, forgot-password and OTP endpoints
- NoSQL-injection protection with `express-mongo-sanitize`
- Input validation with `express-validator`
- Centralised error handling that hides stack traces in production
- JSON body size limit of 10 MB

---

## ☁️ Deployment (Vercel)

The repo includes a `vercel.json` that builds the Express app as a serverless function (`api/index.js`) and the React app as a static build.

1. Push the repository to GitHub and import it in Vercel.
2. Add the backend environment variables from the table above in **Project Settings → Environment Variables**. Use a MongoDB Atlas connection string for `MONGO_URI`.
3. Set `CORS_ORIGIN` to your Vercel domain.
4. Deploy. The API will be served under `/api/*` and the React app on all other routes.

The database connection is cached and awaited before each request, which avoids serverless cold-start errors.

---

## 🗺 Roadmap

- Automated tests (Jest + Supertest) for auth, quiz submission and the recommendation engine
- Stricter production CORS allowlist
- PWA support and offline quiz attempts for low-connectivity schools
- Parent portal and SMS / WhatsApp notifications
- More language packs for question content

---

## 👤 Author

**P. Rishik Reddy**

## 📄 License

MIT. Free for educational use.
