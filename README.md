# MediCare: Doctor Appointment Booking Platform

A full-stack MERN application where patients book appointments with doctors, doctors manage their schedules, and admins approve doctor accounts.

## Live Demo

- **Patient website:** [medicare-frontend-phi.vercel.app](https://medicare-frontend-phi.vercel.app/)
- **Admin dashboard:** [mediacre-dashboard.vercel.app](https://mediacre-dashboard.vercel.app/)
- **Backend API:** [doctorsappointment-25zr.onrender.com](https://doctorsappointment-25zr.onrender.com)

> **Note:** The backend runs on a free hosting tier, so the first request after a period of inactivity may take up to a minute to respond. Please wait for it to wake up.

### Demo Logins

| Role    | Email                 | Password         |
|---------|-----------------------|------------------|
| Patient | `ADD-DEMO-EMAIL`      | `ADD-PASSWORD`   |
| Doctor  | `ADD-DEMO-EMAIL`      | `ADD-PASSWORD`   |
| Admin   | `ADD-DEMO-EMAIL`      | `ADD-PASSWORD`   |

<!-- Create separate demo accounts for this table. Do not use your real credentials. -->

## Screenshots

<!-- Add 3-4 images: home page, booking flow, doctor panel, admin dashboard.
     Upload them to a /screenshots folder in the repo, then use:
     ![Home page](screenshots/home.png) -->

## Features

**Authentication & Authorization**
- Registration and login for patients, doctors, and admins
- JWT-based authentication with role-based access

**Patient**
- Browse doctors by specialty
- Book appointments with validation
- View booking history and appointment status

**Doctor**
- Apply for a doctor account
- View and manage appointments
- Update availability

**Admin**
- Approve or reject doctor applications
- View user and doctor lists
- Block or unblock users

**Notifications & Calendar**
- In-app alerts for new bookings, status changes, and approvals
- Calendar view of appointments

<!-- Before publishing: delete any feature above that you did not actually build.
     If something is only partly built, write "basic" next to it. -->

## Tech Stack

**Frontend:** React.js, Redux, Axios, Tailwind CSS
<!-- Keep only the styling library you actually used: Tailwind CSS or Bootstrap -->

**Backend:** Node.js, Express.js, MongoDB, Mongoose, JWT, bcrypt

**Deployment:** Vercel (frontend and admin), Render (backend), MongoDB Atlas

## Getting Started

### Prerequisites

- Node.js v18 or higher
- A MongoDB Atlas connection string, or MongoDB installed locally
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Surabhi2201/DoctorsAppointment.git
cd DoctorsAppointment
```

### 2. Install dependencies

```bash
# Backend
cd backend
npm install

# Frontend (from the project root)
cd ../frontend
npm install

# Admin dashboard (from the project root)
cd ../admin
npm install
```

<!-- Change the folder names above to match your actual repo structure. -->

### 3. Set up environment variables

Create a `.env` file in the backend folder:

```env
PORT=
MONGODB_URI=
JWT_SECRET=
```

<!-- Replace these with the exact variable names your code uses. Names only, never real values. -->

### 4. Run the app

```bash
# Backend
cd backend
npm run dev

# Frontend
cd frontend
npm run dev

# Admin dashboard
cd admin
npm run dev
```

## What I Learned

- Designing role-based access for three user types (patient, doctor, admin)
- Preventing double bookings and handling appointment status changes
- Deploying a full-stack app across Vercel and Render

<!-- Edit this to match your real experience. Interviewers often ask about it. -->

## Roadmap

- Migrate to Next.js and TypeScript
- Add online payments and email reminders

## Author

**Surabhi**
[GitHub](https://github.com/Surabhi2201)