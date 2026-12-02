# Tabloz API

REST API for **Tabloz**, a multi-tenant digital menu platform for restaurants and cafés. Each restaurant gets its own public menu (by slug) and a dashboard to manage categories, items, offers, and staff, all from a single codebase and database.

- **Live API:** https://menify-qr-menu-backend.vercel.app
- **Frontend:** https://github.com/eslam985/menify-QrMenu-Frontend (live at https://tabloz-bice.vercel.app)

## Tech Stack

| Area | Technology |
| --- | --- |
| Runtime / Framework | Node.js, Express 5 |
| Language | TypeScript |
| Database | PostgreSQL (Supabase) via `pg` |
| Validation | Zod |
| Auth | JWT (access + refresh tokens), bcrypt |
| Uploads | Multer + Cloudinary |
| Email | Nodemailer (password reset) |
| Security | Helmet, CORS allowlist, express-rate-limit |
| Deployment | Vercel |

## Features

- **Multi-tenant by design**: every restaurant is isolated and reachable through a unique, immutable slug (the QR code points to it).
- **Authentication**: login, logout, registration, refresh-token rotation with session tracking, and email-based password reset.
- **Role-based access control**: Admin, Editor, and User (read-only viewer) roles enforced by middleware on the server. The access token carries only the user and session IDs, and the role is read from the database on every request, so a role change takes effect immediately.
- **Staff management**: admins create and manage employee accounts for their restaurant.
- **Menu management**: categories, menu items (with image upload and ordering), offers, and restaurant settings including logo upload.
- **Bulk import**: add many menu items at once from CSV data, through an endpoint or a CLI script.
- **Public endpoints**: fetch a restaurant's full menu by slug and list restaurants, with no authentication.
- **Production concerns**: request-level validation, centralized error handling, request/error file logging, graceful shutdown, and a health-check route.

49 REST endpoints in total. See [`api.http`](./api.http) for ready-to-run example requests (VS Code REST Client).

## Architecture

The code is split into layers, each with one job:

```
route  ->  middleware (JWT, roles, Zod validation)  ->  controller  ->  service  ->  PostgreSQL
```

```
src/
├── config/        # DB pool, CORS, cookies, rate limiter, Cloudinary, mailer, roles
├── controllers/   # HTTP layer: auth/ and data/
├── database/      # schema.sql and SQL migrations
├── middleware/    # verifyJWT, verifyRoles, validation, upload, error handling, logging
│   └── schemas/   # Zod schemas per resource
├── routes/        # api/auth, api/data, api/public, health
├── scripts/       # CLI scripts (menu import)
├── service/       # business logic and SQL queries
├── types/         # shared TypeScript types
└── utils/         # tokens, email templates, CSV, helpers
```

## Getting Started

### Prerequisites

- Node.js 20+
- A PostgreSQL database (a free Supabase project works)
- A Cloudinary account (image uploads)
- An SMTP account (password-reset emails)

### Setup

```bash
git clone https://github.com/eslam985/menify-QrMenu-backend.git
cd menify-QrMenu-backend
npm install
```

1. Copy `.env.example` to `.env` and fill in the values (see [Environment variables](#environment-variables)).
2. Create the tables by running `src/database/schema.sql` on your database, then the files in `src/database/migrations/` in order.
3. Start the dev server:

```bash
npm run dev
```

### Environment variables

| Variable | Description |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string. On Vercel use the Supabase **transaction pooler** (port 6543) |
| `ACCESS_TOKEN_SECRET` | Secret used to sign access tokens |
| `REFRESH_TOKEN_SECRET` | Secret used to sign refresh tokens (use a different value from the access secret) |
| `ACCESS_TOKEN_TTL` | Access token lifetime (default `15m`) |
| `ALLOWED_ORIGINS` | Allowed frontend origin(s) for CORS |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Cloudinary credentials for image uploads |
| `EMAIL_USER`, `EMAIL_PASS` | Gmail address and **App Password** used to send password-reset emails |
| `PORT` | Server port (default `3000`) |
| `NODE_ENV` | `development` or `production` |

The server refuses to start if a required variable is missing.

### Scripts

| Script | Description |
| --- | --- |
| `npm run dev` | Start in watch mode with `tsx` |
| `npm run build` | Compile TypeScript to `dist/` |
| `npm start` | Run the compiled server |
| `npm run type-check` | Type-check without emitting files |

## Author

**Eslam Sayed**: [GitHub](https://github.com/eslam985) · [LinkedIn](https://linkedin.com/in/eslam-sayed-57681740a)