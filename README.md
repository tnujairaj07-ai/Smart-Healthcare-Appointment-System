# NovaCare OS — Smart Healthcare Appointment & Clinical System

A full-stack healthcare appointment, electronic health record (EHR), and clinical workflow platform built with **React**, **Vite**, **Tailwind CSS**, and **Flask**. It supports dedicated **Patient**, **Doctor**, and **Admin** portals covering appointment booking, symptom triage, doctor scheduling, cross-department referrals, QR/PDF prescriptions, pharmacy orders, and clinical analytics.

---

## Key Features

### Patient Portal
- **Appointment Booking & Calendar:** Browse doctors by specialty and location, view availability slots, and manage bookings.
- **AI Symptom Checker (`AiDoctorPage`):** Symptom triage and condition matching powered by NLP (`spaCy`) and clinical rules.
- **Prescriptions & Pharmacy:** View digital prescriptions with QR verification and downloadable PDFs, plus track pharmacy orders.
- **Patient Dashboard & Support:** Manage personal medical history (allergies, chronic conditions, intake details) and submit support tickets.

### Doctor Dashboard (`/doctor`)
- **Clinical Overview & Patient Queue:** Daily appointment queue with symptom severity triage flags and visit status transitions (`in_consult`, `completed`, `no_show`).
- **EHR & Lab Records:** Access-controlled patient record viewer (enforcing treating-doctor authorization) with lab document uploads.
- **Schedule & Slot Management:** Configure recurring weekly `slot_templates`, manage `blocked_dates`, and handle appointment rejections with automated admin support alerts.
- **Cross-Specialty Referrals:** Send, receive, and accept patient referrals across departments with automatic schedule slot blocking.
- **Digital Prescriptions & Analytics:** Generate QR-verified PDF prescriptions and track completed sessions, no-show rates, and case mix analytics.
- **AI Clinical Assistant:** RAG-backed clinical decision support view with indexed clinical guidelines.

### Admin Dashboard
- Manage doctors, verification status, pharmacy inventory (`Product` / `PharmacyOrder`), RAG datasets, and support tickets.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19, Vite 8, React Router v7, Tailwind CSS v4, Oxlint |
| **Backend** | Python, Flask 3.1, Flask-SQLAlchemy, Flask-JWT-Extended, `python-dotenv` |
| **Database** | SQLite (`smart_healthcare.db` by default, configurable via `DATABASE_URL`) |
| **NLP & Documents** | `spaCy` (`en_core_web_sm`), `fpdf`, `qrcode` |
| **Testing** | Python `unittest` |

---

## Project Structure

```text
Smart-Healthcare-Appointment-System/
├── backend/
│   ├── app.py                  # Flask application entry point & startup migrations
│   ├── config.py               # Database & JWT configuration
│   ├── models.py               # SQLAlchemy models (User, Doctor, Appointment, Referral, etc.)
│   ├── init_db.py              # Database initialization script
│   ├── seed_db.py              # Sample seed data script
│   ├── requirements.txt        # Python dependencies
│   ├── routes/                 # Modular route blueprints (auth, patient, doctor, appointment, prescription, ai, analytics)
│   └── tests/                  # Automated unittest suite
├── frontend/
│   ├── package.json
│   └── src/
│       ├── App.jsx             # App routes
│       ├── pages/              # Patient, Doctor, Admin, Pharmacy, AI, Calendar & Support pages
│       └── components/         # Reusable UI & 11 Doctor Dashboard sub-components
└── start_dev.bat               # Windows helper script to start backend & frontend
```

---

## Getting Started

### Prerequisites
- Python 3.10+
- Node.js 18+ and npm

### 1. Backend Setup
```bash
cd backend
python -m venv ../venv

# Windows
..\venv\Scripts\activate
# macOS / Linux
source ../venv/bin/activate

pip install -r requirements.txt
```

Create a `.env` file in `backend/` (optional; falls back to local SQLite):
```env
DATABASE_URL=sqlite:///smart_healthcare.db
JWT_SECRET_KEY=replace-with-a-strong-secret
```

Initialize/seed the database and start the Flask server (port `5000`):
```bash
python init_db.py
python seed_db.py
python app.py
```

### 2. Frontend Setup
In a second terminal:
```bash
cd frontend
npm install
npm run dev
```

The frontend runs at `http://localhost:5173`. (On Windows, you can also run `start_dev.bat` from the root directory once `venv` and `frontend/node_modules` are installed.)

---

## Running Tests

From the `backend/` directory:
```bash
python -m unittest discover -s tests
```

Test modules include:
- `tests/test_doctor_endpoints.py` — EHR access control (`403` protection), rejection support tickets, referral scheduling, and analytics
- `tests/test_ai_diagnostics.py` — AI diagnostic endpoints
- `tests/test_intake_form.py` — Patient intake workflows
- `tests/test_patient_prescriptions.py` — Prescription endpoints
