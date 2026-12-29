# Job Application Tracker

A full-stack application for managing job applications, tracking their progress, and keeping follow-up notes in one place.

## Planned stack

- **Frontend:** React, with Recharts for dashboard charts
- **Backend:** Spring Boot, Spring Security, Spring Data JPA
- **Authentication:** JWT; passwords stored as BCrypt hashes
- **Database:** PostgreSQL

## Core features

- Register and log in
- Create, view, edit, and delete job applications
- Track application stages: Applied, Interview, Offer, and Rejected
- Keep notes and interview preparation details
- Search by company or role; filter by stage and date
- View dashboard totals and counts by current stage
- Keep each user's application data private and associated with their user ID

An application can move to **Rejected** from any stage. Offers can include a decision deadline.

## Initial data model

### `users`

- `id`
- `name`
- `email`
- `password_hash`

### `applications`

The PDF identifies company, role, stage, job link, notes, and date as application information. The implementation should include an application ID and user ID foreign key, plus timestamps as needed.

## API outline

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Create an account |
| `POST` | `/api/auth/login` | Authenticate and issue a JWT |
| `GET` | `/api/applications` | List the signed-in user's applications |
| `POST` | `/api/applications` | Create an application |
| `PUT` | `/api/applications/{id}` | Update an application |
| `DELETE` | `/api/applications/{id}` | Delete an application |
| `GET` | `/api/dashboard/summary` | Return dashboard totals and stage counts |

Protected requests use a JWT. The API must scope application access to the authenticated user.

## Suggested build sequence

1. Build application CRUD APIs and the basic React screens.
2. Add JWT registration, login, and protected routes.
3. Add dashboard summary, search, and filters.
4. Polish the UI and document setup and usage in this README.

## Folder layout

```text
frontend/   React application
backend/    Spring Boot API
 docs/      Source brief and project notes
```

## Source brief

See [`docs/Job Application Tracker.pdf`](docs/Job%20Application%20Tracker.pdf) for the original project overview and mockup.
