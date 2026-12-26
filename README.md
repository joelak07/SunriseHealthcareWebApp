# Sunrise Healthcare

A hospital appointment management web app with separate experiences for **patients**, **doctors** and **administrators**. Patients book consultations and lab tests, doctors manage their schedule and send diagnoses, and admins manage the hospital's doctors.

**Live demo:** [sunrisehealthcare.vercel.app](https://sunrisehealthcare.vercel.app)

> This repository is the React frontend. It talks to a separate REST backend (`hospital-appointment-backend`, hosted on Render).

## Features

### Patients
- **Book a consultation:** pick a specialty and doctor, then choose a date and an available time slot. Availability is checked in real time.
- **Book a lab test:** choose a test, date and slot.
- **Check appointment status:** enter your email and verify with a one-time password (OTP) to see upcoming and previous appointments.
- **Confirmation screen** after a successful booking.

### Doctors
- Secure login (role-based routing after authentication).
- **Dashboard** with today's appointments, plus search by date or patient name.
- **Send a diagnosis** to the patient and mark appointments complete.
- **Profile** page with password change.

### Administrators
- **Admin dashboard** to create, update and delete doctors and view their specialties.
- Manage lab test appointments.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 18, React Router 6 (HashRouter) |
| UI | React Bootstrap, Bootstrap 5, Material UI icons, Font Awesome |
| HTTP | Axios |
| Notifications | React Toastify |
| Backend (separate repo) | REST API on Render |
| Hosting | Vercel |

## Getting Started

### Prerequisites
- Node.js 16+ and npm

### Installation

```bash
git clone https://github.com/joelak07/SunriseHealthcareWebApp.git
cd SunriseHealthcareWebApp
npm install
npm start
```

The app runs at [http://localhost:3000](http://localhost:3000). By default it uses the hosted backend at `https://hospital-appointment-backend.onrender.com`.

### Production build

```bash
npm run build
```

## Project Structure

```
src/
├── App.js              # Route definitions
├── Assets/             # Images and logos
└── components/
    ├── Home.jsx, About.jsx, Navbar.jsx, Footjer.jsx
    ├── Appointment.jsx, Test.jsx, Confirmed.jsx      # Patient booking flow
    ├── Status.jsx, Otp.jsx, VerifiedStatus.jsx, PrevStatus.jsx  # OTP status check
    ├── Login.jsx                                     # Doctor/admin login
    ├── DocDashboard.jsx, MyAppointments.jsx, DocProfile.jsx      # Doctor portal
    └── AdminDashboard.jsx                            # Admin portal
```

## Routes

| Path | Page |
|------|------|
| `/` | Home |
| `/appointment` | Book a consultation |
| `/test` | Book a lab test |
| `/status` → `/patient/otp` → `/verifiedStatus` | Check appointment status with OTP |
| `/login` | Doctor / admin login |
| `/doctor/dashboard`, `/doctor/appointments`, `/doctor/profile` | Doctor portal |
| `/admin/dashboard` | Admin portal |

## Team

Built as a team project. See the [contributors](https://github.com/joelak07/SunriseHealthcareWebApp/graphs/contributors) page.
