# ApnaVakil — Backend API & Socket.IO Server

REST API and real-time messaging server for **ApnaVakil**, built with **Node.js (ES Modules)**, **Express 5**, **Socket.IO**, **MongoDB (Mongoose)**, and **Upstash Redis**.

It serves both the **Frontend** (`frontend/`) and **Admin Panel** (`admin/`).

---

## Tech Stack

| Category | Technology |
| :--- | :--- |
| Runtime & Server | Node.js (ES Modules), Express 5, HTTP + Socket.IO 4 |
| Database & Cache | MongoDB via Mongoose (`dbName: "Vakil"`), Upstash Redis (`@upstash/redis`) |
| Auth & Security | JWT (`jsonwebtoken`) in cookies, `bcryptjs` password hashing |
| AI Integrations | Google Gemini (`@google/genai`), Sarvam AI (`sarvamai` / `sarvam-105b`) |
| Payments | Razorpay (`razorpay`) |
| Media & Uploads | Cloudinary (`cloudinary`), Multer (`multer` — temp dir via `os.tmpdir()`) |
| Email | Nodemailer (`nodemailer` with Gmail SMTP) |

---

## Folder Structure

```text
backend/
├── index.js                  # Express app, CORS, Socket.IO, middleware & MongoDB startup
├── App/
│   ├── Users/
│   │   ├── Routes/           # user, Chatbot, Drafts, payment, contact, print, directChat
│   │   ├── controllers/      # Route handlers & AI prompt/chat logic
│   │   └── models/           # user, History, Drafts, payment, contact, Message, ConnectionRequest
│   └── Admin/
│       ├── Routes/           # user, payment, contact, lawyers
│       ├── controllers/      # Admin & lawyer management handlers
│       └── models/           # lawyers schema
├── middleware/
│   ├── auth1.js              # Global auth & subscription verification middleware
│   ├── auth.js               # Route-level isLoggedIn guard (used by lawyer routes)
│   └── admin.js              # Admin route guard middleware
├── services/
│   ├── aiClient.js           # Sarvam AI wrapper (retries + error handling)
│   ├── auth.js               # JWT sign/verify helpers
│   ├── cloudinary.js         # Cloudinary upload/delete helpers
│   ├── encryption.js         # Password hashing & comparison (bcryptjs)
│   ├── mail.js               # Gmail Nodemailer transport
│   ├── otp.js                # OTP generation/verification helpers
│   ├── redis.js              # Upstash Redis client & helpers
│   ├── socket.js             # Socket.IO setup & realtime messaging/call events
│   └── TempUpload.js         # Multer upload config (writes to os.tmpdir()/uploads)
├── public/                   # Static file root served by express.static
├── .env.example
├── package.json
└── vercel.json               # Optional Vercel deployment config
```

---

## Setup & Installation

### 1. Prerequisites
- Node.js `>= 18` and npm
- MongoDB connection URI (MongoDB Atlas or local)
- Upstash Redis REST database
- API keys for Google Gemini, Sarvam AI, Cloudinary, Razorpay
- Gmail account with **2-Step Verification** enabled and an **App Password**

### 2. Install Dependencies
```bash
cd backend
npm install
```

### 3. Configure Environment Variables
```bash
cp .env.example .env
# Windows PowerShell: Copy-Item .env.example .env
```

| Variable | Required | Description |
| :--- | :---: | :--- |
| `PORT` | Yes | Port for HTTP & Socket.IO server (e.g., `8000`) |
| `production` | Yes | `"true"` in production (strict CORS + `httpOnly`/`secure`/`SameSite=None` cookies), `"false"` locally |
| `FRONTEND_URL` | Yes | Allowed frontend origin (e.g., `http://localhost:5173`) |
| `ADMIN_URL` | Yes | Allowed admin panel origin (e.g., `http://localhost:5174`) |
| `DB_URL` | Yes | MongoDB connection string (connects to DB name `Vakil`) |
| `JWT_SECRET_KEY` | Yes | Secret key used to sign/verify JWT auth cookies |
| `myGMAIL` | Yes | Gmail address used to send OTP and notification emails |
| `password` | Yes | 16-character Gmail App Password for `myGMAIL` |
| `CLOUDINARY_CLOUD_NAME` | Yes | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Yes | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Yes | Cloudinary API secret |
| `GOOGLE_API_KEY` | Yes | Google Gemini API key (`@google/genai`) |
| `systemInstruction` | Yes | System prompt passed to Gemini chat sessions |
| `SARVAM_API_KEY` | Yes | Sarvam AI subscription key (`services/aiClient.js`) |
| `RAZORPAY_KEY_ID` | Yes | Razorpay Key ID |
| `RAZORPAY_KEY_SECRET` | Yes | Razorpay Key Secret |
| `RAZORPAY_PLAN_ID` | No | Legacy/optional (only in commented-out subscription code) |
| `UPSTASH_REDIS_REST_URL` | Yes | Upstash Redis REST endpoint URL |
| `UPSTASH_REDIS_REST_TOKEN` | Yes | Upstash Redis REST bearer token |

### 4. Start the Server
```bash
npm start
```
Runs `nodemon index` and connects to MongoDB before listening on `PORT`.

---

## API Routes Overview

All routers are mounted at `/` in [`index.js`](index.js).

### Health Check
- `GET /` — Returns `"hello world"`

### Auth & User (`App/Users/Routes/user.js`)
- `POST /register` — Register a new user
- `POST /login` — Authenticate user/lawyer/admin & set JWT cookie
- `GET /me` — Get current authenticated user
- `POST /logout` — Clear auth cookie
- `POST /sendotp` — Send OTP email for verification/reset
- `POST /fgtpwd` — Reset password using OTP

### AI Chatbot & Drafts (`Chatbot.js`, `Drafts.js`, `print.js`)
- `POST /chat` — Send message (with optional `file` upload) to Gemini legal chatbot
- `GET /fetchHistory` — Fetch user chat history
- `POST /DraftChat` — Generate/refine legal drafts via Sarvam AI
- `POST /fetchDrafts` — Fetch saved legal drafts
- `POST /editDraft` — Inline selection editing on a draft
- `POST /format` — Format document for printing/PDF export

### Payments & Contact (`payment.js`, `contact.js`)
- `POST /payment` — Create Razorpay order
- `POST /verifyPayment` — Verify Razorpay payment signature
- `POST /savePayment` — Save payment record
- `GET /getPayments` — Fetch user payment history
- `POST /contact` — Submit contact form inquiry

### Direct Chat (`directChat.js`)
- `GET /direct-chat/conversations` — List user/lawyer conversations
- `GET /direct-chat/messages/:conversationId` — Fetch messages in a conversation
- `POST /direct-chat/messages` — Send a direct chat message over HTTP
- `POST /direct-chat/upload` — Upload chat attachment (`file`)

### Lawyers & Admin (`App/Admin/Routes/`)
- `POST /getUsers` — List all users (Admin)
- `POST /getAllPayments` — List all payments (Admin)
- `POST /getAllContact` — List all contact inquiries (Admin)
- `POST /createLawyer` — Create lawyer profile with image upload (`image`)
- `POST /updateLawyer` — Update lawyer details (Admin)
- `GET|POST /fetchLawyer` — List lawyers
- `GET|POST /lawyer/:id` — Fetch single lawyer profile
- `POST /askLawyer` — Send connection/inquiry message to a lawyer
- `GET|POST /user-connections` — Fetch user's lawyer connections *(requires `isLoggedIn`)*
- `GET|POST /lawyer-me` — Fetch logged-in lawyer profile *(requires `isLoggedIn`)*
- `POST /lawyer-update-profile` — Update own lawyer profile & image *(requires `isLoggedIn`)*
- `GET|POST /lawyer-requests` — Fetch incoming connection requests *(requires `isLoggedIn`)*
- `POST /lawyer-request-status` — Accept/reject connection request *(requires `isLoggedIn`)*

---

## Troubleshooting & Notes

- **CORS in production:** When `production=true`, only `FRONTEND_URL` is allowed by `corsOptions` in `index.js`. If your admin panel runs on a separate domain in production, update `corsOptions.origin` to include `ADMIN_URL` as an array.
- **Email errors (Nodemailer):** Gmail rejects normal account passwords — generate an **App Password** under Google Account Security and store it in `password`.
- **Admin guard check:** Review `middleware/admin.js` before deploying publicly — the configured `adminRoutes` paths should match the actual mounted admin routes (`/getUsers`, `/getAllPayments`, `/getAllContact`).
- **Uploads:** Multer writes temporary files to `os.tmpdir()/uploads` (`services/TempUpload.js`), not `backend/temp/`.
