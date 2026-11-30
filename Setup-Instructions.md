# Setup Instructions

## Requirements

- Node.js 22 or later
- Python 3.12 or later
- Access to the team's Supabase project (ask a team member for the keys)

## 1. Clone the repository

```bash
git clone https://github.com/hatem-ibrahimm/soen341.git
cd soen341
git switch develop
npm install          # installs the Supabase command line tool
```

## 2. Backend

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env             # then fill in the values below
python -m src.main.app           # runs on http://127.0.0.1:5000
```

| Key in `backend/.env` | Where to find it |
|---|---|
| `SUPABASE_URL` | Supabase → Project Settings → API |
| `SUPABASE_KEY` | Supabase → Project Settings → API keys (publishable key) |
| `SUPABASE_SERVICE_KEY` | Supabase → Project Settings → API keys (secret key). Needed for uploads and recruiter sign-up |
| `DATABASE_URL` | Supabase → Connect → **Session pooler** connection string |
| `GEMINI_API_KEY` | Google AI Studio. Needed for AI resume feedback and job matching |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` | Optional. Without them, email notifications are skipped |

Never commit `.env`.

## 3. Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev          # http://localhost:5173
```

`npm run dev:mock` runs the frontend alone, with sample data and a demo user.

## 4. Database

```bash
npx supabase login
npx supabase link --project-ref <project-ref>
npx supabase db push
```

## Common problems

| Problem | Fix |
|---|---|
| "Unable to determine account role" when logging in | `DATABASE_URL` points to the wrong database, or uses the direct host. Use the Session pooler string from Supabase → Connect |
| "Invalid API key" | `SUPABASE_URL` and `SUPABASE_KEY` come from different projects |
| "Email rate limit exceeded" while testing | Supabase → Authentication → Sign In / Providers → turn off "Confirm email" while testing |
| AI feedback says "Missing key inputs" | Add `GEMINI_API_KEY` to `backend/.env` |
| `supabase: command not found` | Use `npx supabase ...` after running `npm install` in the repository root |
