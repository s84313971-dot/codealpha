# Eventora — Event Registration System

Eventora is a full-stack event registration platform built as a premium, responsive SaaS experience. Members can discover events, reserve a spot, manage their plans and account. Admins get event publishing, attendance management, Cloudinary-ready imagery, and analytics.

## Highlights

- Premium Vite + React interface with Tailwind, glass surfaces, subtle gradients, Framer Motion, skeleton states, toasts, empty states, responsive navigation, and dark mode.
- Event discovery with keyword search, category/location filters, sorting, pagination, event detail pages, related events, and seat availability.
- JWT authentication with bcrypt password hashing, protected routes, role-based admin controls, and validated forms.
- Duplicate-registration prevention, atomic capacity increments, cancellation seat release, participant status management, and dashboard statistics.
- Modular Express/Mongoose API with validation, error middleware, indexes, Cloudinary image uploads, a seed script, and concise API documentation.

## Stack

| Area | Technology |
| --- | --- |
| Client | React 18, Vite, Tailwind CSS, React Router, Axios, Framer Motion, React Hook Form, Zod, React Hot Toast, Lucide |
| API | Node.js, Express, Mongoose, express-validator, JWT, bcryptjs |
| Data & media | MongoDB and optional Cloudinary |

## Local setup

### 1. Prerequisites

- Node.js 20+
- MongoDB 7+ running locally, or a MongoDB Atlas connection string

### 2. Configure environments

Copy the examples and fill in the server secret:

```powershell
Copy-Item backend/.env.example backend/.env
Copy-Item frontend/.env.example frontend/.env
```

Set `MONGO_URI` and a long, unique `JWT_SECRET` in `backend/.env`. `CLIENT_URL` should match the Vite URL (`http://localhost:5173` by default).

To enable image upload, also set `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, and `CLOUDINARY_API_SECRET`.

### 3. Install and seed

```powershell
npm install
npm run install:all
npm run seed --prefix backend
```

The seed creates event data and two demo accounts:

| Role | Email | Password |
| --- | --- | --- |
| Admin | `admin@eventora.dev` | `admin123` |
| Member | `maya@eventora.dev` | `user123` |

Change or remove these credentials outside local development.

### 4. Run the app

```powershell
npm run dev
```

- Web app: [http://localhost:5173](http://localhost:5173)
- API health endpoint: [http://localhost:5000/api/health](http://localhost:5000/api/health)

Run separately if preferred:

```powershell
npm run dev --prefix backend
npm run dev --prefix frontend
```

## Project layout

```text
event_management_system/
├── frontend/
│   └── src/
│       ├── components/     # reusable visual primitives
│       ├── context/        # auth and theme state
│       ├── data/           # shared category metadata
│       ├── layouts/        # public and dashboard shells
│       ├── pages/          # public, attendee, and admin screens
│       ├── services/       # Axios API client
│       └── utils/
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   └── utils/
└── docs/API.md
```

## Production notes

- Use a managed MongoDB deployment and a long secret stored only in deployment environment variables.
- Set `CLIENT_URL` to the exact production frontend origin (or a comma-separated allow list); do not use a wildcard CORS origin with credentials.
- Put the API behind HTTPS and use a managed secret store. Consider rate limiting, email verification/password reset, observability, and a transactional MongoDB deployment for high-concurrency registration workloads.
- Cloudinary uploads remain server-side and accept image files up to 5 MB. Add an image transformation policy in Cloudinary for stricter delivery optimization.

## API reference

See [docs/API.md](docs/API.md) for every endpoint, permissions, supported filters, request bodies, and error format.
