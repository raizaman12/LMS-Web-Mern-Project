# 🎓 LearnHub — Full Stack MERN LMS

A complete Learning Management System built with the MERN stack.

---

## 🚀 Quick Setup (3 Steps)

### Prerequisites
- Node.js v18+
- MongoDB (local or MongoDB Atlas)
- npm

---

### Step 1 — Backend Setup

```bash
cd backend
npm install
```

Create `.env` file (already included), make sure `MONGO_URI` is correct.

```bash
# Seed demo data (admin, instructor, student + 6 courses)
npm run seed

# Start backend server
npm run dev
```

Backend runs at → http://localhost:5000

---

### Step 2 — Frontend Setup

```bash
cd frontend
npm install
npm start
```

Frontend runs at → http://localhost:3000

---

### Step 3 — Login with Demo Accounts

| Role       | Email                  | Password  |
|------------|------------------------|-----------|
| Admin      | admin@lms.com          | admin123  |
| Instructor | instructor@lms.com     | test123   |
| Student    | student@lms.com        | test123   |

---

## 📁 Project Structure

```
lms/
├── backend/
│   ├── config/         → DB connection
│   ├── controllers/    → Business logic
│   ├── middleware/     → Auth, error handling
│   ├── models/         → Mongoose schemas
│   ├── routes/         → Express routes
│   ├── seed.js         → Demo data seeder
│   ├── server.js       → Entry point
│   └── .env            → Environment variables
│
└── frontend/
    └── src/
        ├── components/ → Navbar, Footer, CourseCard
        ├── context/    → Auth context
        ├── pages/      → All pages
        │   ├── auth/       → Login, Register
        │   ├── student/    → Dashboard, MyCourses, Profile
        │   ├── instructor/ → Dashboard, CreateCourse, etc.
        │   └── admin/      → Dashboard, Users, Analytics
        ├── routes/     → Protected route wrappers
        └── services/   → Axios API calls
```

---

## 🛠️ Technologies

**Backend:** Node.js, Express.js, MongoDB, Mongoose, JWT, Bcrypt, Dotenv  
**Frontend:** React.js, React Router v6, Axios, Bootstrap 5, React Bootstrap, React Icons, React Toastify

---

## 🔌 API Endpoints

| Method | Route | Access |
|--------|-------|--------|
| POST | /api/auth/register | Public |
| POST | /api/auth/login | Public |
| GET | /api/auth/me | Private |
| GET | /api/courses | Public |
| POST | /api/courses | Instructor |
| PUT | /api/courses/:id | Instructor |
| DELETE | /api/courses/:id | Instructor/Admin |
| POST | /api/courses/:id/lessons | Instructor |
| POST | /api/enroll | Student |
| GET | /api/enroll/my-courses | Student |
| GET | /api/users | Admin |
| DELETE | /api/users/:id | Admin |
| GET | /api/users/admin/analytics | Admin |

---

## 👥 User Roles

- **Admin** — Manage all users, courses, view analytics
- **Instructor** — Create/edit/delete own courses, upload lessons
- **Student** — Browse courses, enroll, track progress
