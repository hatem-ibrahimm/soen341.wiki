# Database

CareerConnect uses Supabase: a PostgreSQL database, Supabase Auth for accounts and Supabase Storage for files. The whole database is built from the files in `supabase/migrations/`, applied in order of their timestamp.

## Tables

| Table | What it stores | Added |
|---|---|---|
| `profiles` | One row per account: name, title, email, phone, location, bio, picture | Sprint 1 |
| `work_experiences`, `education`, `skills` | Profile sections | Sprint 1–2 |
| `resumes` | Uploaded resume details; the file itself is in the `resumes` storage bucket | Sprint 2 |
| `jobs` | Postings: title, company, location, category, description, skills, salary range, status (`draft`, `published`, `closed`, `archived`), application deadline | Sprint 2–3 |
| `applications` | A job seeker's application: job, resume, cover letter, contact email and phone, status | Sprint 2 |
| `recruiters` | Recruiter and company details, created at sign-up | Sprint 3 |
| `notifications` | In-app notifications and their read status | Sprint 3 |
| `application_status_history` | Every status an application went through, with the date | Sprint 3 |
| `interviews` | Scheduled interviews and whether a reminder was sent | Sprint 3 |
| `resume_feedback` | The last AI feedback for each resume | Sprint 4 |
| `interview_options` | Interview times proposed by the recruiter, and the one the candidate confirmed | Sprint 4 |
| `interview_messages` | Messages between the recruiter and the candidate about an interview | Sprint 4 |

Storage buckets: `resumes` and `profile-pictures`. Both are private.

## Automatic behaviour

- **Sign-up:** `handle_new_user` creates the profile. `handle_new_recruiter` creates the recruiter record when the account is a recruiter.
- **Status history:** `log_application_status` adds a history row whenever an application is created or its status changes.
- **Timestamps:** `updated_at` columns are kept current by a trigger.
- **Clean-up:** deleting an account deletes everything that belongs to it.

## Security

Row level security is on for every table:

- Job seekers see and change only their own profile, resumes, applications and notifications.
- Job seekers only see published jobs.
- Recruiters manage only their own postings, and see only the applicants, profiles and resumes of people who applied to them.
- Only the recruiter of the posting and the candidate can see an interview, its proposed times and its messages.
- Status history cannot be edited, and AI feedback can only be read by the backend.

## Working with migrations

```bash
npx supabase migration new <short_name>   # creates a new, empty migration file
npx supabase db push --dry-run            # shows what would be applied online
npx supabase db push                      # applies it to the online database
npx supabase migration list               # compares the repository with the online database
```

Rules:

- Never edit or rename a migration that has already been pushed. Add a new one instead.
- Make every database change through a migration, not in the Supabase dashboard, so the repository stays the single source of truth.

## Tests

`supabase/tests/sprint2_acceptance.sql`, `sprint3_acceptance.sql` and `sprint4_acceptance.sql` check the behaviour above. Each one creates its own test data and rolls it back. See [[Testing and CI|Testing-and-CI]].
