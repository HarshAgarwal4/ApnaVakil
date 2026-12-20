# ApnaVakil — Admin Panel

Administrative dashboard for **ApnaVakil**, built with **React 19**, **Vite 7**, **Tailwind CSS 4**, **Zustand**, and **Axios**.

Provides authorized administrators with a unified interface to manage:
- **Dashboard** overview
- **Users** list and account details
- **Payments** history and status
- **Contact Inquiries** submitted via the platform
- **Lawyers** directory (create and update lawyer profiles)

---

## Tech Stack

| Category | Packages |
| :--- | :--- |
| Framework & Build | React 19, Vite 7, `@vitejs/plugin-react` |
| Styling | Tailwind CSS 4 (`@tailwindcss/vite`) |
| Routing & State | React Router 7, Zustand 5 |
| HTTP & Forms | Axios (`withCredentials: true`), React Hook Form, React Toastify |

---

## Folder Structure

```text
admin/
├── public/                 # Static assets (vite.svg favicon)
├── src/
│   ├── components/         # Sidebar, Dashboard, Users, Payments, Contacts, Lawyers, LawyerForm
│   ├── pages/              # Login, Home, Loading, Unauth
│   ├── services/           # Routes.jsx, Authentication.jsx, axios.jsx
│   ├── zustand/            # Global state store (store.jsx)
│   ├── App.jsx             # Root component
│   ├── index.css           # Tailwind CSS entry styles
│   └── main.jsx            # React entry point
├── .env.example
├── eslint.config.js
├── index.html
├── package.json
└── vite.config.js
```

---

## Setup & Installation

### 1. Prerequisites
- Node.js `>= 18` and npm
- Running ApnaVakil backend server (see [`../backend/README.md`](../backend/README.md))
- An account in MongoDB with admin privileges

### 2. Install Dependencies
```bash
cd admin
npm install
```

### 3. Configure Environment Variables
```bash
cp .env.example .env
# Windows PowerShell: Copy-Item .env.example .env
```

| Variable | Required | Description | Example |
| :--- | :---: | :--- | :--- |
| `VITE_REACT_APP_BACKEND_URL` | Yes | Base URL of the ApnaVakil backend API | `http://localhost:8000` |
| `VITE_RAZORPAY_KEY_ID` | No | Optional / currently unused in `admin/src/` | `rzp_test_...` |

### 4. Run Development Server
```bash
npm run dev
```
If `frontend/` is already running on `http://localhost:5173`, Vite will typically start `admin/` on `http://localhost:5174`. Add that exact URL to `ADMIN_URL` in `backend/.env`.

---

## Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start Vite dev server with HMR |
| `npm run build` | Build production bundle into `dist/` |
| `npm run preview` | Preview the production `dist/` build locally |
| `npm run lint` | Run ESLint across the project |

---

## Routes

Defined in [`src/services/Routes.jsx`](src/services/Routes.jsx):

| Path | Access | Description |
| :--- | :--- | :--- |
| `/login` | Public | Admin sign-in page |
| `/` | Protected | Admin dashboard (`Sidebar` + tabbed management views) |

---

## Deployment Notes

- Build static output with `npm run build` (outputs to `dist/`).
- **Apache SPA routing:** If deploying on Apache hosting, place `.htaccess` inside `admin/public/.htaccess` so Vite copies it into `dist/` on every build (otherwise a clean build overwrites `dist/.htaccess`).
- Set `VITE_REACT_APP_BACKEND_URL` to your deployed backend HTTPS URL before building.
- Ensure the backend's CORS configuration allows your deployed admin origin when `production=true`.
