# UniRequest – University Request & Approval Portal

UniRequest is a web-based platform designed to simplify university request submissions and approval processes. It allows students to submit requests online, track their progress, and receive feedback, while reviewers manage approvals and administrators oversee the entire system.

## Live Demo

- **Frontend:** https://unirequest-portal-client-team.vercel.app
- **Backend:** https://unirequest-portal-server-team.onrender.com

## Team Members

| Name | Student ID |
|---|---|
| SM Tawfiq | 20234203043 |
| Richi Binte Forhad | 20234203008 |
| SK Tanvir | 20234203012 |
| MD Ibrahim Sheikh | 20234203021 |
| MD Sajedul Islam | 20234203034 |

## Technology Stack

**Frontend:** Next.js, React, Tailwind CSS, shadcn/ui

**Backend:** Node.js, Express.js

**Database:** MongoDB Atlas

**Authentication & Security:** Better Auth, JWT, JOSE

**File Storage:** Cloudinary, ImgBB

**Additional Tools:** Recharts, Sonner, Lucide React, Git, GitHub

## User Roles

- **Student:** Submit requests, upload documents, track status, and view request history.
- **Reviewer:** Review submitted requests, approve or reject applications with remarks.
- **Admin:** Manage users, roles, categories, and monitor requests through an analytics dashboard.

## Key Features

- Secure authentication and role-based access control.
- Dynamic university request categories.
- Online request submission with document uploads.
- Search, filtering, and sorting.
- Request status tracking and history timeline.
- Reviewer approval and rejection workflow.
- Admin dashboard with statistics and charts.
- Profile management with photo upload.
- Responsive interface with light and dark themes.

## Installation & Setup

**Prerequisites:** Node.js 20.9+, npm, and MongoDB Atlas account.

### 1. Clone the repositories

Clone the frontend and backend repositories separately.

### 2. Install dependencies

Frontend:
```bash
npm install
```

Backend:
```bash
npm install
```

### 3. Environment Configuration

Configure the required environment variables in `.env.local` (frontend) and `.env` (backend).

**Frontend variables:**
- `BETTER_AUTH_SECRET`
- `BETTER_AUTH_URL`
- `DB_URI`
- `NEXT_PUBLIC_API_URL`

**Backend variables:**
- `DB_URI`
- `CLIENT_URL`
- `CLOUDINARY_CLOUD_NAME`
- `CLOUDINARY_API_KEY`
- `CLOUDINARY_API_SECRET`
- `IMGBB_API_KEY`

### 4. Run the Application

Start the backend:
```bash
npm start
```

Start the frontend:
```bash
npm run dev
```

Frontend: `http://localhost:3000`

Backend: `http://localhost:5000`

## Database Setup

- Create a MongoDB Atlas cluster.
- Configure the `DB_URI` environment variable in both applications.
- The database name is `unirequest-portal`.
- Required collections are created through the application.

## Demo Accounts

| Role | Email |
|---|---|
| Admin | admin@gmail.com |
| Reviewer | reviewer1@gmail.com |
| Student 1| student1@gmail.com |

**Password for Admin:** `Admin@gmail.com`
**Password for Reviewer:** `reviewer1@gmail.com`
**Password for Student 1:** `Student1@gmail.com`

## Optional Features

- Light and Dark Mode.
- Request Statistics and Analytics.

---

**UniRequest – Making University Requests Simpler, Faster, and More Transparent.**