# Testing and CI

## Kinds of tests

| Kind | Where | Tool | What it checks |
|---|---|---|---|
| Backend unit tests | `backend/tests/` | pytest | Each API endpoint and service, with the database and AI mocked |
| Frontend unit tests | `frontend/tests/unit/` | Vitest | Helpers: filters, formatting, password rules, API mapping |
| Frontend acceptance tests | `frontend/tests/acceptance/` | Vitest and React Testing Library | Each user story, by clicking through the real app in demo mode |
| Database acceptance tests | `supabase/tests/` | SQL | Each database feature and security rule, plus the whole structure |

## Running them

```bash
# backend
cd backend && python -m pytest tests/

# frontend
cd frontend
npm run lint
npm run test:unit
npm run test:acceptance
```

For the database, paste `supabase/tests/sprint4_acceptance.sql` (or `sprint2_` / `sprint3_`) into the Supabase SQL Editor and run it. Every row must say PASS. The tests create their own data and roll it back, so they are safe on the online database.

## Acceptance test issues

Each acceptance test has an issue titled `S<sprint> - AT<number> - <name>`. It describes the scenario (Given / When / Then) and names the test file and test IDs that automate it. It is a sub-issue of the user story it checks.

## Continuous integration

GitHub Actions runs the tests automatically:

| Workflow | Steps |
|---|---|
| `backend-tests.yml` (pushes to `develop` and `feature/**`, pull requests into `develop`) | Install Python packages, then run all backend unit tests. A second job starts a local Supabase, applies every migration and the seed, and runs the database acceptance tests |
| `frontend-tests.yml` (pushes that change `frontend/`, pull requests into `develop` and `main`) | `npm ci`, lint, unit tests, acceptance tests, production build |

Pull requests should only be merged when both workflows pass.
