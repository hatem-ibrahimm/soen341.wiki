# Repository Structure

```
soen341/
├── frontend/                 React app
│   ├── src/
│   │   ├── features/         one folder per feature (profile, jobs, applications, ...)
│   │   ├── components/       shared components and recruiter pages
│   │   └── services/         API calls to the backend
│   ├── tests/
│   │   ├── unit/             frontend unit tests
│   │   └── acceptance/       frontend acceptance tests
│   └── package.json
├── backend/
│   ├── src/main/             Flask app (app.py) and one module per feature
│   ├── tests/                backend unit tests
│   ├── docs/                 API documentation
│   └── requirements.txt
├── supabase/
│   ├── migrations/           database schema, applied in order
│   ├── tests/                database acceptance tests
│   ├── seed.sql              demo data
│   └── config.toml
├── docs/
│   ├── meeting_minutes/      minutes of every sprint
│   └── sprint_1/             project documents
├── AI_logs/                  AI usage log per member and sprint
├── Contribution_Logs/        contribution log per member and sprint
├── .github/
│   ├── workflows/            CI: backend-tests.yml, frontend-tests.yml
│   ├── ISSUE_TEMPLATE/       issue forms
│   └── PULL_REQUEST_TEMPLATE.md
├── package.json              Supabase command line tool
└── README.md
```

| Folder | Owner |
|---|---|
| `frontend/` | Alexi, Cristina |
| `backend/` | Ariana, Parsa, Mujdeh |
| `supabase/` | Hatem, Mujdeh |
