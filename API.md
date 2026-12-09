# YMBA Management System - API Documentation

## 1. API Overview

This document describes the REST API endpoints of the YMBA Management System.

## 2. Base URL

For local development:

```text
http://localhost:3000/api
```

The application exposes Next.js App Router API routes under `src/app/api`.

## 3. Authentication

The system uses JWT authentication with HTTP-only access and refresh cookies.

- Access tokens expire after 15 minutes.
- Refresh tokens expire after 7 days.
- Passwords are hashed with bcrypt.
- The server enforces `ADMIN` or `STUDENT` roles.
- Protected routes require a valid `access_token` cookie.

### Authentication endpoints

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| POST | `/api/auth/login` | Sign in and set authentication cookies | Public |
| POST | `/api/auth/logout` | Clear authentication cookies | Public |
| POST | `/api/auth/refresh` | Renew the access token | Public |
| GET | `/api/auth/me` | Get the current authenticated user | Authenticated |

### Login request

```json
{
  "email": "admin@example.com",
  "password": "Admin123!"
}
```

### Login response

```json
{
  "user": {
    "id": "user-id",
    "name": "Administrator",
    "email": "admin@example.com",
    "role": "ADMIN"
  }
}
```

## 4. API Endpoints

### Admin: Dashboard

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/admin/stats` | Get student, course, enrollment, and active-course totals |

### Admin: Students

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/admin/students` | Search and paginate students |
| POST | `/api/admin/students` | Create a student |
| PATCH | `/api/admin/students/[id]` | Update a student |
| DELETE | `/api/admin/students/[id]` | Delete a student |

Student list query parameters:

| Parameter | Type | Example | Description |
|-----------|------|---------|-------------|
| `search` | string | `Alex` | Search name, email, or student ID |
| `page` | integer | `1` | Page number; each page contains 10 records |

Create/update student fields:

```json
{
  "name": "Jordan Lee",
  "email": "jordan@example.com",
  "password": "Student123!",
  "studentId": "STU-1002",
  "phone": "+1 555 0102",
  "role": "STUDENT"
}
```

Only `name` and `email` are required when creating a student. `password` is optional and defaults to `Student123!`.

### Admin: Courses

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/admin/courses` | Search, filter, and paginate courses |
| POST | `/api/admin/courses` | Create a course |
| PATCH | `/api/admin/courses/[id]` | Update a course |
| DELETE | `/api/admin/courses/[id]` | Delete a course |

Course list query parameters:

| Parameter | Type | Example | Description |
|-----------|------|---------|-------------|
| `search` | string | `Computer` | Search title or course code |
| `active` | string | `true` | Filter by `true` or `false` |
| `page` | integer | `1` | Page number; each page contains 10 records |

Create/update course fields:

```json
{
  "code": "CS102",
  "title": "Computer Networks",
  "description": "Network protocols and architecture",
  "credits": 3,
  "active": true
}
```

### Admin: Enrollments

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/admin/enrollments` | Enroll a student in a course |
| DELETE | `/api/admin/enrollments` | Remove a student's course enrollment |

Enrollment request:

```json
{
  "userId": "student-id",
  "courseId": "course-id"
}
```

### Student

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/student/profile` | Get the authenticated student's profile |
| PATCH | `/api/student/profile` | Update the authenticated student's profile |
| GET | `/api/student/courses` | Get the authenticated student's courses |

Profile update fields:

```json
{
  "name": "Alex Morgan",
  "phone": "+1 555 0100",
  "bio": "Computer science student"
}
```

## 5. Error Handling

The API may return:

| Status | Meaning |
|--------|---------|
| 200 | Successful request |
| 201 | Resource created |
| 400 | Invalid input or request body |
| 401 | Missing or invalid authentication |
| 403 | User is authenticated but lacks the required role |
| 404 | Resource not found |
| 500 | Internal server error |

Example validation error:

```json
{
  "error": "Invalid input",
  "details": []
}
```

## 6. Notes

- `PUT` is not used; implemented update endpoints use `PATCH`.
- Generic `/api/students` and `/api/courses` routes are not implemented. Use the role-specific admin routes above.
- Student routes require `STUDENT` role.
- Admin routes require `ADMIN` role.
- Authenticated cookies are HTTP-only and should not be read by browser JavaScript.
