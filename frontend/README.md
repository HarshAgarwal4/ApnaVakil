# ApnaVakil — Frontend

The client- and lawyer-facing web application for **ApnaVakil**, built with **React 19**, **Vite 7**, **Tailwind CSS 4**, **DaisyUI 5**, **Zustand**, and **Socket.IO Client**.

It includes:
- AI Legal Chatbot (Google Gemini) with file uploads & chat history
- AI Legal Document Drafting & Formatting (Sarvam AI) with print/PDF export
- Lawyer Directory, Profiles & Connection Requests
- Dedicated Lawyer Dashboard (overview, profile, requests, direct chat, preview, settings)
- Real-time client–lawyer chat and call modal (Socket.IO)
- Razorpay subscription payments
- PWA support (`public/manifest.json`, `public/sw.js`, install prompt)

---

## Tech Stack

| Category | Packages |
| :--- | :--- |
| Framework & Build | React 19, Vite 7, `@vitejs/plugin-react` |
| Styling & UI | Tailwind CSS 4, DaisyUI 5, Framer Motion, Lucide React, React Icons |
| Routing & State | React Router 7, Zustand 5 |
| Networking & Realtime | Axios (`withCredentials: true`), Socket.IO Client |
| Forms & Notifications | React Hook Form, React Toastify |
| Content & PDF | `react-markdown`, `remark-gfm`, `remark-breaks`, `react-syntax-highlighter`, `jspdf` |

---

## Folder Structure

```text
frontend/
├── public/                 # Static assets, manifest.json, sw.js
├── src/
│   ├── components/         # Chatbots, draft editor, lawyer cards, modals, calls, print, payment
│   ├── LawyerPanel/        # Modular lawyer dashboard & tabs
│   ├── pages/              # Route-level pages (Home, Login, SignUp, Dashboard, Lawyers, legal pages)
│   ├── services/           # Routes.jsx, axios.jsx, socket.js, Authentication.jsx, PaidPage.jsx
│   ├── zustand/            # Global Zustand store (store.jsx)
│   ├── App.jsx             # Root app wrapper
│   ├── index.css           # Tailwind CSS + DaisyUI entry styles
│   ├── toast.css           # Toastify responsive overrides
│   └── main.jsx            # React entry point
├── .env.example
├── eslint.config.js
├── index.html
├── package.json
├── vercel.json             # SPA rewrite config for Vercel
└── vite.config.js
```

---

## Setup & Installation

### 1. Prerequisites
- Node.js `>= 18` and npm
- Running ApnaVakil backend server (see [`../backend/README.md`](../backend/README.md))

### 2. Install Dependencies
```bash
cd frontend
npm install
```

### 3. Configure Environment Variables
```bash
cp .env.example .env
# Windows PowerShell: Copy-Item .env.example .env
```

| Variable | Required | Description | Example |
| :--- | :---: | :--- | :--- |
| `VITE_REACT_APP_BACKEND_URL` | Yes | Backend API and Socket.IO base URL | `http://localhost:8000` |
| `VITE_BACKEND_URL` | No | Optional fallback URL read by `src/services/socket.js` if `VITE_REACT_APP_BACKEND_URL` is unset | `http://localhost:8000` |
| `VITE_RAZORPAY_KEY_ID` | Yes | Razorpay **public** key ID used by `src/components/payment.jsx` | `rzp_test_...` |

### 4. Run Development Server
```bash
npm run dev
```
Default URL: `http://localhost:5173`

---

## Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start Vite dev server with HMR |
| `npm run build` | Build production bundle into `dist/` |
| `npm run preview` | Preview the production `dist/` build locally |
| `npm run lint` | Run ESLint across the project |

---

## Application Routes

Defined in [`src/services/Routes.jsx`](src/services/Routes.jsx):

| Path | Access | Description |
| :--- | :--- | :--- |
| `/` | Public | Landing page (`Home`) |
| `/signup` | Public | User registration |
| `/login` | Public | User & lawyer login |
| `/forget-password` | Public | OTP-based password reset |
| `/disclaimer` | Public | Legal disclaimer |
| `/privacy-policy` | Public | Privacy policy |
| `/terms-and-conditions` | Public | Terms & conditions |
| `/dashboard` | Protected | Main AI chatbot & drafting workspace |
| `/lawyers` | Protected + Paid | Browse & connect with lawyers |
| `/lawyer/:id` | Protected | Public lawyer profile page |
| `/lawyer/dashboard` | Protected | Lawyer dashboard panel |
| `/lawyer-panel` | Protected | Alias for lawyer dashboard panel |

---

## Deployment

- Configured for **Vercel** via `vercel.json` (SPA fallback rewrites).
- Set `VITE_REACT_APP_BACKEND_URL` and `VITE_RAZORPAY_KEY_ID` in your hosting provider's environment settings before building.
- Ensure the backend's `FRONTEND_URL` matches the deployed frontend origin and `production=true` is set on the backend so cross-origin JWT cookies work over HTTPS.

---

## Notes & Troubleshooting

- **Cookies / Auth failing locally:** Axios uses `withCredentials: true`. Verify `production=false` in `backend/.env` and that `FRONTEND_URL` matches your dev server origin.
- **Missing default avatar asset:** Several components fall back to `/profile.png`, which is not currently present in `public/`. Add `public/profile.png` to avoid broken fallback avatar images.
- **Case-sensitive builds (Linux/Vercel):** Watch mixed-case imports such as `DraftUserMSg.jsx` and `DraftBotSidebarMSg.jsx` so import paths match filenames exactly.