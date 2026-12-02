# MediCare – Doctor Appointment Booking System
 
A full-stack MERN application where patients browse doctors by specialty and book appointments, and administrators manage doctors, appointments and patient messages from a dedicated admin portal.
 
## Live Demo
 
| Project | Link |
|---------|------|
| Patient website | [medicare-frontend-phi.vercel.app](https://medicare-frontend-phi.vercel.app/) |
| Admin dashboard | [mediacre-dashboard.vercel.app](https://mediacre-dashboard.vercel.app/) |
| Backend API | [doctorsappointment-25zr.onrender.com](https://doctorsappointment-25zr.onrender.com) |
 
> **Note:** The backend runs on a free hosting tier, so the first request after a period of inactivity can take up to a minute. Please wait for it to wake up.
 
### Demo Logins
 
| Role    | Email              | Password         |
|---------|--------------------|------------------|
| Patient | `riya@example.com`   | `12345678`   |
| Admin   | `admin@medicare.com`   | `Admin@12345`   |
 
> Use dedicated demo accounts here, never your real credentials.
 
## Screenshots
 
### Patient Website
 
| Home (logged out) | Home (logged in) |
|:-:|:-:|
| ![Home page](screenshots/image.png) | ![Home page, logged in](screenshots/home-patient.png) |
 
| Create Account | Book Appointment |
|:-:|:-:|
| ![Create account](screenshots/new-account.png) | ![Appointment form](screenshots/appointment.png) |
 
**Browse doctors by specialty**
 
![Doctor cards](screenshots/doctors-frontend.png)
 
**Mobile responsive**
 
| Navigation menu | Doctor search and filters |
|:-:|:-:|
| <img src="screenshots/mobile-menu.png" width="220" alt="Mobile menu"> | <img src="screenshots/mobile-view.png" width="220" alt="Mobile doctor search and filters"> | <img src="screenshots/mobile-doctors.png" width="220" alt="Mobile doctor cards"> |
 
### Admin Portal
 
| Login | Overview |
|:-:|:-:|
| ![Admin login](screenshots/admin-login.png) | ![Admin overview](screenshots/admin-dashboard.png) |
 
**Manage doctors**
 
![Admin doctors](screenshots/admin-doctors.png)
 
## Features
 
**Patient website**
- Create an account and sign in
- Browse doctors by specialty, with search and specialty filters
- Book an appointment by choosing a department and doctor
- Fully responsive layout for mobile and desktop
**Admin portal**
- Secure administrator login
- Overview dashboard with totals for appointments, doctors, pending and confirmed bookings
- Appointment table with patient, date, doctor, department and status
- Change appointment status (Pending / Confirmed) and mark appointments as visited
- View all registered doctors with contact details and active status
- Add new doctors and add other admins
- Messages section for patient enquiries
## Tech Stack
 
| Layer | Technologies |
|-------|--------------|
| Frontend | React.js, Axios |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Auth | JWT, bcrypt |
| Deployment | Vercel (patient site and admin), Render (API), MongoDB Atlas |
 
## Project Structure
 
```
DoctorsAppointment/
├── backend/     # Express API
├── frontend/    # Patient website
└── admin/       # Admin dashboard
```
 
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
 
# Patient website
cd ../frontend
npm install
 
# Admin dashboard
cd ../admin
npm install
```
 
### 3. Set up environment variables
 
Create a `.env` file in the `backend` folder:
 
```env
PORT=
MONGODB_URI=
JWT_SECRET=
```
 
Replace these with the exact variable names your code uses. Add values locally only and never commit them.
 
### 4. Run the app
 
Open three terminals, one per project:
 
```bash
# Terminal 1 – Backend
cd backend
npm run dev
 
# Terminal 2 – Patient website
cd frontend
npm run dev
 
# Terminal 3 – Admin dashboard
cd admin
npm run dev
```
 
Use `npm start` instead of `npm run dev` if that is what your `package.json` defines.
 
## Author
 
**Surabhi Waghmare** – [GitHub](https://github.com/Surabhi2201)
 