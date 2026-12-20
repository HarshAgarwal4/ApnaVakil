# ApnaVakil

**ApnaVakil** is a full-stack Indian legal assistance platform built with the **MERN stack**. It provides AI-powered legal chat and document drafting, lawyer discovery, real-time client–lawyer messaging and calls, Razorpay subscriptions, and an admin management portal.

---

## Repository Structure

```text
ApnaVakil/
├── frontend/          # User & Lawyer React web app (Vite + Tailwind CSS + DaisyUI)
│   ├── .env.example
│   └── README.md
├── backend/           # Express 5 API & Socket.IO server (MongoDB + Redis + AI)
│   ├── .env.example
│   └── README.md
├── admin/             # Admin management dashboard (React + Vite + Tailwind CSS)
│   ├── .env.example
│   └── README.md
└── README.md          # This file
```

| Service | Folder | Default Local URL | Docs |
| :--- | :--- | :--- | :--- |
| **Backend API & Socket.IO** | `backend/` | `http://localhost:8000` | [backend/README.md](backend/README.md) |
| **Frontend (Client & Lawyer Panel)** | `frontend/` | `http://localhost:5173` | [frontend/README.md](frontend/README.md) |
| **Admin Panel** | `admin/` | `http://localhost:5174` *(next free Vite port)* | [admin/README.md](admin/README.md) |

---

## Tech Stack

- **Frontend & Admin:** React 19, Vite 7, Tailwind CSS 4, DaisyUI 5 (frontend), React Router 7, Zustand, Axios, Socket.IO Client
- **Backend:** Node.js (ES Modules), Express 5, Socket.IO, MongoDB (Mongoose), Upstash Redis, JWT cookies
- **AI & Services:** Google Gemini (`@google/genai`), Sarvam AI (`sarvamai`), Cloudinary, Nodemailer (Gmail), Razorpay

---

## Prerequisites

- **Node.js** `>= 18` and **npm**
- **MongoDB** database (local or MongoDB Atlas)
- **Upstash Redis** REST URL & token
- API credentials for **Google Gemini**, **Sarvam AI**, **Cloudinary**, **Razorpay**, and a **Gmail App Password** (for OTP emails)

---

## Quick Start (Local Development)

Run each service in a separate terminal:

### 1. Backend
```bash
cd backend
npm install
cp .env.example .env    # Windows PowerShell: Copy-Item .env.example .env
# Fill in all required values in backend/.env
npm start
```

### 2. Frontend
```bash
cd frontend
npm install
cp .env.example .env    # Windows PowerShell: Copy-Item .env.example .env
# Verify VITE_REACT_APP_BACKEND_URL and VITE_RAZORPAY_KEY_ID
npm run dev
```

### 3. Admin Panel
```bash
cd admin
npm install
cp .env.example .env    # Windows PowerShell: Copy-Item .env.example .env
# Verify VITE_REACT_APP_BACKEND_URL
npm run dev
```

> **Note on CORS:** In local development (`production=false`), `backend/index.js` allows `FRONTEND_URL`, `ADMIN_URL`, `http://localhost:5173`, and `http://localhost:3000`. Make sure `ADMIN_URL` in `backend/.env` matches the port Vite assigns to `admin/` (e.g., `http://localhost:5174`).

---

## Environment Files

Each app includes its own `.env.example` template with placeholder values:

- [`backend/.env.example`](backend/.env.example)
- [`frontend/.env.example`](frontend/.env.example)
- [`admin/.env.example`](admin/.env.example)

Never commit real `.env` files or API secrets to version control.

---

## Detailed Documentation

- [Frontend Setup & Docs](frontend/README.md)
- [Backend API, Services & Setup Docs](backend/README.md)
- [Admin Panel Setup & Docs](admin/README.md)
