# Faculty Evaluation System — Boilerplate

A full-stack boilerplate for building a **Faculty Evaluation System**. It provides a complete, working foundation with role-based portals, JWT authentication, evaluation workflows, and PDF report generation — ready to be customized for any institution.

---

## Project Overview

This boilerplate removes the guesswork from starting a faculty evaluation project. It ships with a fully functional backend API, a multi-portal frontend, and a relational database schema so developers can focus on customization rather than building from scratch.

**What it solves:**
- Setting up a multi-role authentication system (Admin, School Head, Student)
- Building evaluation form workflows from zero
- Generating structured PDF performance reports
- Managing faculty, subjects, semesters, and accounts in one place

---

## Features

### Admin Portal
- Super Admin, Executive Office (EO), and Data Center (DC) sub-roles with granular permissions
- Manage student and school head accounts (create, update, toggle status, reset passwords)
- Manage faculty profiles with Cloudinary photo uploads
- Build and manage evaluation questionnaires (survey questions)
- Control academic semesters (open/close evaluation periods)
- Monitor real-time evaluation submission status
- Generate and export faculty performance reports as PDF

### School Head Portal
- View faculty members assigned to their department
- Submit faculty evaluations
- Access department-level performance reports

### Student Portal
- View assigned faculty per semester
- Submit evaluation forms with structured scoring
- Track personal evaluation history

### System-wide
- JWT-based authentication for all three user roles
- Cookie-based session management on the frontend
- Role and permission-based route protection
- Responsive UI across all portals
- Landing page with feature overview

---

## Tech Stack

### Frontend
| Technology | Version | Purpose |
|---|---|---|
| Next.js (App Router) | 16.2.10 | React framework |
| React | 19.2.4 | UI library |
| TypeScript | ^5 | Type safety |
| Tailwind CSS | ^4 | Styling |
| NextUI | ^2.4.x | UI component library |
| jsPDF | ^4.2.1 | PDF report generation |

### Backend
| Technology | Version | Purpose |
|---|---|---|
| Node.js | 18+ | Runtime |
| Express | ^5.2.1 | Web framework |
| MySQL2 | ^3.23.1 | Database driver |
| jsonwebtoken | 9.0.2 | JWT authentication |
| bcryptjs | ^3.0.3 | Password hashing |
| Cloudinary SDK | ^2.6.1 | Profile photo storage |
| multer | ^2.0.1 | File upload handling |
| dotenv | ^17.4.2 | Environment config |
| nodemon | ^3.1.14 | Dev auto-restart |

### Database
- MySQL 8

---

## Project Structure

```
faculty-evaluation-boilerplate/
├── backend/
│   ├── mysql/
│   │   └── database.sql          # Full database schema and seed
│   ├── migrations/
│   │   └── add_section_to_subjects.sql
│   ├── src/
│   │   ├── config/
│   │   │   ├── db.js             # MySQL connection pool
│   │   │   └── cloudinary.js     # Cloudinary configuration
│   │   ├── controller/
│   │   │   ├── authController.js
│   │   │   ├── adminController.js
│   │   │   ├── studentController.js
│   │   │   ├── schoolHeadController.js
│   │   │   ├── facultyController.js
│   │   │   ├── evaluationController.js
│   │   │   ├── surveyQuestionController.js
│   │   │   ├── semesterController.js
│   │   │   ├── subjectController.js
│   │   │   ├── permissionController.js
│   │   │   └── uploadController.js
│   │   ├── middleware/
│   │   │   ├── verifyToken.js    # JWT verification + role guards
│   │   │   └── errorHandler.js   # Global error handler
│   │   ├── routes/
│   │   │   ├── auth.js
│   │   │   ├── admins.js
│   │   │   ├── students.js
│   │   │   ├── schoolHeads.js
│   │   │   ├── faculty.js
│   │   │   ├── evaluations.js
│   │   │   ├── surveyQuestions.js
│   │   │   ├── semesters.js
│   │   │   ├── subjects.js
│   │   │   └── upload.js
│   │   └── seed/
│   │       └── adminSeed.js      # Seeds the default Super Admin account
│   ├── server.js                 # Express app entry point
│   ├── .env.example              # Environment variable template
│   └── package.json
│
├── frontend/
│   ├── app/
│   │   ├── admin/                # Admin portal pages
│   │   ├── eo/                   # Executive Office portal
│   │   ├── dc/                   # Data Center portal
│   │   ├── faculty/              # School Head portal pages
│   │   ├── user/                 # Student portal pages
│   │   ├── api/                  # Next.js API routes (proxy to backend)
│   │   ├── login/                # Shared login entry
│   │   ├── layout.tsx            # Root layout
│   │   └── page.tsx              # Landing page entry
│   ├── components/
│   │   ├── admin/                # Admin UI components
│   │   ├── faculty-portal/       # School Head UI components
│   │   ├── user/                 # Student UI components
│   │   ├── auth/                 # Auth forms, loading screen, logout
│   │   └── start/                # Landing page components
│   ├── lib/
│   │   ├── reports/              # PDF export logic
│   │   ├── admin/                # Admin nav and helpers
│   │   ├── faculty-portal/       # School head nav and helpers
│   │   ├── user/                 # Student nav and helpers
│   │   └── types/                # Shared TypeScript types
│   ├── hooks/                    # Custom React hooks
│   ├── public/
│   │   ├── school-logo.png       # Replace with your school logo
│   │   └── icons/
│   │       └── sidebar-logo.png  # Replace with your sidebar logo
│   ├── .env                      # Frontend environment variables
│   └── package.json
│
├── .gitignore
└── README.md
```

---

## Prerequisites

Make sure you have the following installed before starting:

| Tool | Version | Download |
|---|---|---|
| Node.js | 18 or higher | https://nodejs.org |
| npm | 9 or higher | Included with Node.js |
| MySQL | 8.0 | https://dev.mysql.com/downloads |
| Git | Any | https://git-scm.com |

You also need a free [Cloudinary](https://cloudinary.com) account for profile photo uploads.

---

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Dxnnnn/faculty-evaluation-boilerplate.git
cd faculty-evaluation-boilerplate
```

### 2. Install backend dependencies

```bash
cd backend
npm install
```

### 3. Install frontend dependencies

```bash
cd ../frontend
npm install
```

---

## Environment Variables

### Backend

Copy the example file and fill in your values:

```bash
cd backend
cp .env.example .env
```

Open `.env` and configure:

```env
# Server
PORT=5000
FRONTEND_URL=http://localhost:3000

# Database
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=faculty_evaluation

# JWT
JWT_SECRET=your_strong_jwt_secret_here
JWT_EXPIRES_IN=6d

# Cloudinary (get these from cloudinary.com/console)
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
CLOUDINARY_UPLOAD_PRESET=faculty_profiles
```

### Frontend

The frontend `.env` is already configured for local development:

```env
BACKEND_URL=http://localhost:5000
NEXT_PUBLIC_API_URL=http://localhost:5000
```

Update these values if your backend runs on a different host or port.

---

## Database Configuration

### 1. Create the database

Log in to MySQL and create the database:

```sql
CREATE DATABASE faculty_evaluation;
```

### 2. Import the schema

```bash
mysql -u root -p faculty_evaluation < backend/mysql/database.sql
```

This creates all required tables: `admins`, `students`, `school_heads`, `faculty`, `subjects`, `evaluations`, `survey_questions`, `semesters`, and more.

### 3. Seed the default Super Admin account

```bash
cd backend
npm run seed
```

This creates a default admin account. Update the credentials in `src/seed/adminSeed.js` before running:

```js
email: "admin@yourschool.edu",
password: "ChangeMe@2024",
```

> ⚠️ Change the default password immediately after first login.

---

## Running the Project

### Development mode

Open **two terminals** and run each server separately.

**Terminal 1 — Backend:**
```bash
cd backend
npm run dev
```
The backend starts at `http://localhost:5000`.

**Terminal 2 — Frontend:**
```bash
cd frontend
npm run dev
```
The frontend starts at `http://localhost:3000`.

### Production mode

**Backend:**
```bash
cd backend
npm start
```

**Frontend:**
```bash
cd frontend
npm run build
npm start
```

---

## Available Scripts

### Backend (`backend/`)

| Script | Command | Description |
|---|---|---|
| `dev` | `npm run dev` | Start server with nodemon (auto-restart on changes) |
| `start` | `npm start` | Start server with Node.js (production) |
| `seed` | `npm run seed` | Seed the default Super Admin account |

### Frontend (`frontend/`)

| Script | Command | Description |
|---|---|---|
| `dev` | `npm run dev` | Start Next.js development server |
| `build` | `npm run build` | Build for production |
| `start` | `npm start` | Start the production build |
| `lint` | `npm run lint` | Run ESLint |

---

## API Documentation

All API routes are prefixed with `/api`. Protected routes require a `Bearer` token in the `Authorization` header.

### Authentication

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/api/auth/login` | Public | Admin login |
| POST | `/api/auth/register-admin` | Public | Register a new admin |
| POST | `/api/students/login` | Public | Student login |
| POST | `/api/school-heads/login` | Public | School head login |

### Students

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/api/students` | Admin | Get all students |
| POST | `/api/students` | Admin | Create a student |
| PUT | `/api/students/:id` | Admin | Update a student |
| PATCH | `/api/students/:id/toggle` | Admin | Toggle student active status |
| PATCH | `/api/students/:id/reset-password` | Admin | Reset student password |
| DELETE | `/api/students/:id` | Admin | Delete a student |
| GET | `/api/students/me` | Student | Get own profile |
| PUT | `/api/students/me/password` | Student | Change own password |

### School Heads

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/api/school-heads` | Admin | Get all school heads |
| POST | `/api/school-heads` | Admin | Create a school head |
| PUT | `/api/school-heads/:id` | Admin | Update a school head |
| PATCH | `/api/school-heads/:id/toggle` | Admin | Toggle active status |
| PATCH | `/api/school-heads/:id/reset-password` | Admin | Reset password |
| DELETE | `/api/school-heads/:id` | Admin | Delete a school head |
| GET | `/api/school-heads/me` | School Head | Get own profile |
| PUT | `/api/school-heads/me/password` | School Head | Change own password |

### Faculty

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/api/faculty` | Public | Get all faculty |
| GET | `/api/faculty/by-department/:department` | Public | Get faculty by department |
| GET | `/api/faculty/for-student` | Public | Get faculty for evaluation forms |
| POST | `/api/faculty` | Admin | Create a faculty member |
| PUT | `/api/faculty/:id` | Admin | Update a faculty member |
| PATCH | `/api/faculty/:id/toggle` | Admin | Toggle active status |
| DELETE | `/api/faculty/:id` | Admin | Delete a faculty member |

### Evaluations

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/api/evaluations` | Authenticated | Get all evaluations |
| POST | `/api/evaluations` | Authenticated | Submit an evaluation |

### Survey Questions

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/api/survey-questions` | Public | Get all questions |
| POST | `/api/survey-questions` | Admin | Create a question |
| PUT | `/api/survey-questions/:id` | Admin | Update a question |
| DELETE | `/api/survey-questions/:id` | Admin | Delete a question |
| PATCH | `/api/survey-questions/reorder` | Admin | Reorder questions |
| PATCH | `/api/survey-questions/bulk-status` | Admin | Bulk update status |
| POST | `/api/survey-questions/bulk` | Admin | Bulk create questions |

### Semesters

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/api/semesters/active` | Public | Get active semesters |
| GET | `/api/semesters/all-public` | Public | Get all semesters (public) |
| GET | `/api/semesters` | Admin | Get all semesters (admin) |
| POST | `/api/semesters` | Admin | Create a semester |
| PATCH | `/api/semesters/:id/toggle` | Admin | Open or close a semester |
| DELETE | `/api/semesters/:id` | Admin | Delete a semester |

### Subjects

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/api/subjects` | Public | Get all subjects |
| POST | `/api/subjects` | Admin | Create a subject |
| PUT | `/api/subjects/:id` | Admin | Update a subject |
| DELETE | `/api/subjects/:id` | Admin | Delete a subject |

### Upload

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/api/upload/image` | Admin | Upload a profile photo to Cloudinary |

---

## Branding Customization

This boilerplate uses generic placeholder text. Replace the following before deploying:

| What | Where |
|---|---|
| `Your School Name` | Search and replace in all frontend source files |
| `school-logo.png` | `frontend/public/school-logo.png` |
| `sidebar-logo.png` | `frontend/public/icons/sidebar-logo.png` |
| Seed admin email | `backend/src/seed/adminSeed.js` |

---

## Error Handling and Troubleshooting

### Backend won't start
- Check that your `.env` file exists and all required variables are filled in.
- Make sure MySQL is running and the `faculty_evaluation` database exists.
- Verify `DB_PASSWORD` in `.env` matches your MySQL root password.

### Frontend shows a network error
- Confirm the backend is running on port `5000`.
- Check that `BACKEND_URL` in `frontend/.env` matches your backend address.

### Login fails with valid credentials
- Run `npm run seed` to create the default admin account.
- Make sure `JWT_SECRET` in `.env` is set and not empty.

### Cloudinary upload fails
- Verify all three Cloudinary values (`CLOUD_NAME`, `API_KEY`, `API_SECRET`) are correct in `.env`.
- Ensure the upload preset name in `CLOUDINARY_UPLOAD_PRESET` matches the one in your Cloudinary dashboard.

### Port already in use
- Change `PORT` in `backend/.env` to another port (e.g. `5001`) and update `BACKEND_URL` in `frontend/.env` to match.

---

## Contributing Guidelines

Contributions are welcome. Follow these steps:

1. Fork the repository.
2. Create a new branch: `git checkout -b feature/your-feature-name`
3. Make your changes and commit: `git commit -m "Add your feature"`
4. Push to your branch: `git push origin feature/your-feature-name`
5. Open a Pull Request and describe your changes clearly.

**Guidelines:**
- Keep changes focused — one feature or fix per pull request.
- Follow the existing code style and folder structure.
- Do not commit `.env` files or credentials.
- Test your changes before submitting.

---

## License

This project is licensed under the **ISC License**.
