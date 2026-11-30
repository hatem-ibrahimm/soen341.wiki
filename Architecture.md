# Architecture

CareerConnect has three parts:

```
 Browser                Backend                     Supabase
┌──────────────┐  /api  ┌──────────────────┐  SQL   ┌──────────────────────┐
│ React (Vite) │ ─────► │ Flask (Python)   │ ─────► │ PostgreSQL database  │
│ frontend/    │ ◄───── │ backend/         │        │ Auth (accounts)      │
└──────────────┘  JSON  │                  │ ─────► │ Storage (files)      │
                        │                  │ ─────► Google Gemini (AI)    │
                        └──────────────────┘        └──────────────────────┘
```

## Frontend (`frontend/`)

- React 19 single-page app built with Vite. React Router handles the pages.
- `src/features/` holds one folder per feature: profile, jobs, applications, analytics, notifications, resumeFeedback and jobMatching. The recruiter dashboard pages are in `src/components/`.
- `src/services/` has one API file per feature. Every call goes through `apiClient.js`, which adds the login token.
- During development, Vite forwards `/api` requests to the backend at `127.0.0.1:5000`.
- **Demo mode** (`npm run dev:mock`) replaces the backend with sample data, so the app works without a server.

## Backend (`backend/`)

- A Flask app in `src/main/app.py` registers the routes of each feature module. For example, `application_tracking.py`, `recruiter_postings.py`, `notifications.py` and `interview_coordination.py`.
- Each request carries the user's Supabase login token. The backend checks it, then works out the role (job seeker or recruiter) from the account or from the `recruiters` table.
- Database access goes through `psycopg2` using `DATABASE_URL`. Files go to Supabase Storage using the service key.
- AI features (`ai_resume_service.py`, `ai_job_matching_service.py`) send resume text and job data to Google Gemini, with contact information removed, and check the answer before returning it.
- Email notifications go out through SMTP when it is configured.

## Database (`supabase/`)

- Supabase PostgreSQL, built entirely from the files in `supabase/migrations/`.
- Supabase Auth stores accounts. A trigger creates a profile at sign-up, and a recruiter record when the recruiter role is chosen.
- Row level security is on for every table, so each user can only reach their own data.
- See [[Database]].

## Main API routes

| Area | Routes |
|---|---|
| Accounts | `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me` |
| Profile | `GET/PUT /api/profiles/<id>`, `GET/PUT /api/profiles/<id>/sections/<section>`, `/picture`, `/resume` |
| Jobs | `GET /api/jobs` (search and filters), `GET /api/jobs/<id>` |
| Applications | `POST/GET /api/applications`, `GET /api/applications/<id>`, `PATCH /api/applications/<id>/status` |
| Recruiter | `GET/POST /api/recruiter/jobs`, `GET/PATCH/DELETE /api/recruiter/jobs/<id>`, `GET /api/recruiter/jobs/<id>/applications`, `GET /api/recruiter/applications/<id>` (+ `/resume`, `/interviews`) |
| Interviews | `GET /api/applications/<id>/interview`, `POST .../interview/options`, `PATCH .../options/<id>/final`, `POST .../interview/messages` |
| Notifications | `GET /api/notifications`, `GET /api/notifications/unread-count`, `PATCH /api/notifications/<id>/read` |
| Analytics | `GET /api/analytics/applications`, `.../history`, `.../activity` |
| AI | `POST /api/profiles/<id>/resume/feedback`, `POST /api/profiles/<id>/job-matches` |

Detailed endpoint documentation is in `backend/docs/`.
