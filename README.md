# Student & Course Management

A Next.js App Router application with JWT authentication, role-based access, SQL/Prisma, and Docker support.

## Features

- Admin and student roles with protected server routes
- Access and refresh token cookies, bcrypt passwords, logout
- Admin dashboard, student/course CRUD, search, pagination, course enrollment APIs
- Student profile editing and course listing
- Prisma migrations and seed data
- Docker Compose deployment

## Local setup

1. Copy `.env.example` to `.env`.
2. Install dependencies: `npm install`
3. Apply migrations: `npm run db:deploy`
4. Seed accounts: `npm run db:seed`
5. Start Next.js: `npm run dev`

Open `http://localhost:3000`.

The local environment uses SQLite (`prisma/dev.db`) and requires no separate database server. PostgreSQL can be restored by changing the Prisma provider and datasource for a production deployment.

## Docker

```bash
docker compose up --build
```

Docker Compose uses a persistent SQLite volume, applies migrations, seeds accounts, and starts the app.

## Seed accounts

- Admin: `admin@example.com` / `Admin123!`
- Student: `student@example.com` / `Student123!`

Change `SEED_ADMIN_PASSWORD` before deployment. Never commit real secrets.

## API documentation

See [API.md](API.md) for authentication, admin, student, and enrollment endpoints.

## Production

Set `DATABASE_URL`, `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, and `NEXT_PUBLIC_APP_URL` in the deployment environment. Replace seed and JWT placeholders before deployment.
