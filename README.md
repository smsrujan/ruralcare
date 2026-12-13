# RuralCare

### An Integrated Digital Healthcare Support System for Rural Communities

RuralCare is a web-based application that gives rural patients and doctors one common place to manage health information, find doctors, book appointments, look up healthcare services and record emergency alerts with location details.

It was built as the **3rd Semester Community Project (1BCP308)** at the Department of Computer Science & Engineering, **Dayananda Sagar College of Engineering, Bengaluru** (Academic Year 2026–2027).

---

## Table of Contents

- [About the Project](#about-the-project)
- [Problem Statement](#problem-statement)
- [Features](#features)
- [User Roles](#user-roles)
- [Tech Stack](#tech-stack)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Security and Privacy](#security-and-privacy)
- [Testing](#testing)
- [Limitations](#limitations)
- [Future Scope](#future-scope)
- [SDG Mapping](#sdg-mapping)
- [Team](#team)

---

## About the Project

People living in rural areas often struggle to find the right doctor, keep their medical records in one place, book appointments and get help quickly in an emergency. Much of this still depends on paper records, phone calls and travelling to another village or town.

RuralCare brings these needs together in a single application with separate interfaces for **patients** and **doctors**. Profiles, digital Health Cards, doctor details, doctor-patient connections, healthcare services, appointments and emergency alerts all live in one connected system.

## Problem Statement

| Problem | How RuralCare helps |
| --- | --- |
| Limited doctors and medical facilities | Doctor Details with specialisations, working hours and availability |
| No centralised health records | Digital Health Card with a unique Health ID |
| Difficulty booking and tracking appointments | Appointment booking with a visible status (Pending to Completed) |
| Delays in communicating during emergencies | Emergency Alert record with GPS location, when permission is granted |
| Healthcare information is hard to find | Services module for hospitals, labs, camps and schemes |

## Features

RuralCare is organised around **eight main domains**:

1. **Profile**: create, view and update personal or professional details such as name, contact, address and emergency contact.
2. **Dashboard**: a central view of upcoming appointments, recent activity and quick links to every domain.
3. **Health Card**: a digital card with a unique Health ID and QR code, plus sections for allergies, medical notes, chronic conditions, records and diagnostic reports.
4. **Doctor Details**: doctor profiles with qualifications, specialisation, hospital, working hours, availability and contact details, with search and filters.
5. **Connecting Doctor to Patient**: search for a doctor, send a consultation request and exchange messages.
6. **Services**: nearby hospitals, pharmacies, ambulance contacts, laboratories, health camps, vaccination information, government healthcare schemes and health awareness.
7. **Doctor Appointment**: choose a doctor, date, time slot and consultation type, then track the request status. Doctors can manage appointments and availability.
8. **Emergency Alert System**: describe an emergency, share browser GPS location, save an alert record and view alert history.

**Common behaviour across the app**

- Forms validate required fields before submission.
- Pages show loading, success and error states.
- Role-specific pages need an authenticated session.
- Data is read from and saved to the Supabase backend.
- Responsive layout for laptop, tablet and mobile browsers.

## User Roles

| Role | What they can do |
| --- | --- |
| **Patient** | Register and log in, manage their profile and Health Card, browse doctors and services, send connection requests, book appointments and raise emergency alerts |
| **Doctor** | Log in through a separate doctor login, review appointment requests and connections, manage availability and respond to patients |

Doctor registration is handled as a separate request flow so that professional details can be reviewed. Protected routes also check that a doctor account is verified.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Languages | HTML, CSS, JavaScript, TypeScript |
| Frontend | React with React Router |
| Build tool | Vite |
| Styling | Tailwind CSS |
| Backend platform | Supabase |
| Authentication | Supabase Auth |
| Database | PostgreSQL (cloud) with Row-Level Security |
| Location | Browser Geolocation API |
| Tools | Visual Studio Code, Node.js, Git and GitHub |

## System Architecture

RuralCare follows a browser-based client and cloud-service design:

```
Patient / Doctor (Browser)
          |
React + TypeScript interface (Vite)
          |
React Router + Protected Routes (login and role checks)
          |
Service functions + Supabase client
          |
Supabase Auth  +  PostgreSQL database (Row-Level Security)
```

**Layers**

1. **Presentation:** React and TypeScript pages, forms, dashboard cards and responsive layouts.
2. **Routing and access:** React Router with protected routes that check login status, role and doctor verification.
3. **Application services:** context and service functions that load and update profiles, doctors, appointments, connections, messages and emergency records.
4. **Backend:** Supabase Auth and the Supabase JavaScript client.
5. **Database:** PostgreSQL tables for profiles, health cards, appointments, connections, medical records, services, emergency alerts and notifications.

**Typical workflow:** open the site, choose patient or doctor login, authenticate, land on the role dashboard, use a domain (for example, book an appointment), data is saved through Supabase, and the result or error is shown.

## Project Structure

Key files in the repository:

```
src/
├── App.tsx                        # Route configuration
├── lib/
│   └── supabaseClient.ts          # Supabase client setup
├── components/
│   └── ProtectedRoute.tsx         # Authentication and role checks
└── pages/
    ├── Login / DoctorLogin / Register / ForgotPassword
    ├── Profile
    ├── Dashboard
    ├── HealthCardPage
    ├── DoctorDetails
    ├── DoctorPatientConnection
    ├── Services
    ├── DoctorAppointment
    └── EmergencyAlert
```

**Application routes**

| Route | Page |
| --- | --- |
| `/login` | Patient login |
| `/doctor-login` | Doctor login |
| `/register` | Registration |
| `/forgot-password` | Password recovery |
| `/dashboard` | Patient dashboard |
| `/doctor-dashboard` | Doctor dashboard |
| `/profile` | Profile |
| `/health-card` | Digital Health Card |
| `/doctors` | Doctor Details |
| `/connect-doctor` | Connecting Doctor to Patient |
| `/services` | Healthcare Services |
| `/appointments` | Doctor Appointment |
| `/emergency` | Emergency Alert System |

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (LTS version recommended)
- npm
- A [Supabase](https://supabase.com/) project (URL and publishable key)
- A modern web browser

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/smsrujan/ruralcare.git
   cd ruralcare
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Set up environment variables**

   Create a `.env` file in the project root:

   ```env
   VITE_SUPABASE_URL=your-supabase-project-url
   VITE_SUPABASE_PUBLISHABLE_KEY=your-supabase-publishable-key
   ```

   > Use only the public (publishable) key in the frontend. Never put a service-role key in browser code, and never commit your `.env` file.

4. **Start the development server**

   ```bash
   npm run dev
   ```

5. **Open the app** at the local address shown in the terminal (usually `http://localhost:5173`).

If the Supabase values are missing, the app shows a configuration error instead of creating a fake login session.

## Security and Privacy

- Separate patient and doctor routes, with role checks on every protected page.
- Supabase Auth handles login, session persistence and token refresh.
- Row-Level Security (RLS) in PostgreSQL limits each record to its owner and authorised roles.
- Only the public key is used in browser code.
- QR codes carry an opaque identifier, not private medical details.
- Secrets are kept outside the public repository.

Frontend route protection improves navigation but does not replace database policies. Access to patient and doctor records must be enforced by RLS.

## Testing

The main user paths were checked using the application screens and test scenarios:

| Test | Expected result |
| --- | --- |
| Patient login | Valid credentials open the patient area; invalid credentials show an error |
| Protected route | Unauthenticated or wrong-role access is redirected or denied |
| Appointment booking | Missing date, time or reason is rejected; a valid request gets a status |
| GPS permission | Allowed: coordinates are shown. Denied: location shown as unavailable |
| Emergency record | Saved record is shown as logged, not as ambulance dispatch |
| Responsive layout | Navigation and forms stay usable at smaller widths |

## Limitations

Please read before using or demonstrating the project:

- **An emergency alert is only a saved record.** It does **not** dispatch an ambulance. Users must call the local emergency number for urgent help.
- RuralCare does not replace a hospital information system and does not provide medical diagnosis.
- SMS delivery, OTP verification, ambulance dispatch, payments and live audio/video consultation are **not implemented**. They would need separate services, credentials and testing.
- The app depends on internet access, a compatible browser, configured Supabase services and valid database policies.
- GPS depends on browser permission and device availability.
- Facility details and phone numbers in the Services module should be verified before real-world use.

## Future Scope

- Multilingual support
- Telemedicine (video / audio consultations)
- Real-time doctor availability
- SMS and emergency notifications
- Secure medical report management
- AI-assisted healthcare information
- Mobile application
- Low-bandwidth accessibility
- Advanced security and privacy features

## SDG Mapping

| Goal | How RuralCare contributes |
| --- | --- |
| **SDG 3**: Good Health and Well-being | Easier access to healthcare information, doctor discovery, appointments and emergency communication |
| **SDG 9**: Industry, Innovation and Infrastructure | Uses web technologies and cloud services for digital healthcare access |
| **SDG 10**: Reduced Inequalities | Reduces information and access barriers faced by rural communities |

## Team

| Name | USN |
| --- | --- |
| Shruti | 1DS25CS261 |
| Srujan SM | 1DS25CS272 |
| Yashwanth KC | 1DS25CS315 |

**Project Guide:** Mr. Shashidhara S C
**Institution:** Dayananda Sagar College of Engineering, Bengaluru (Autonomous Institution affiliated to VTU, Belagavi)
**Department:** Computer Science & Engineering

---

*RuralCare: Bridging the Gap Between Rural Communities and Accessible Healthcare.*
