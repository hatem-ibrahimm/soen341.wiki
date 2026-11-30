# Project Management

## Milestones

Each sprint has a milestone, and every issue and pull request is assigned to the milestone of the sprint it belongs to.

| Milestone | Due | Goal |
|---|---|---|
| Sprint 1 | Sep 28 | Team setup, registration, login and profiles |
| Sprint 2 | Oct 26 | Profile and resumes, job search, applying and tracking |
| Sprint 3 | Nov 16 | Recruiter dashboard and applicants, notifications, analytics, interviews, AI resume feedback |
| Sprint 4 | Nov 30 | AI job matching, interview coordination, final testing and documentation |

## Project board

The board lists every issue with its status:

| Column | Meaning |
|---|---|
| Backlog | Planned, not ready to start |
| Ready | Ready to be picked up |
| In Progress | Someone is working on it |
| In Review | Pull request open, waiting for review |
| Done | Merged and verified |

Each item also has an assignee, labels, priority, estimate, target date and milestone.

## Issues

Every issue uses one of the forms in `.github/ISSUE_TEMPLATE/`, and its title follows one pattern:

| Type | Title | Label |
|---|---|---|
| User story | `S4 - US01 - Receive AI Job Matching Suggestions` | `type: user-story` |
| Task | `S4 - T01 - AI Job Matches Page` | `type: task` |
| Acceptance test | `S4 - AT01 - ...` | `type: acceptance-test` |
| Bug | `Bug - ...` | `type: task` |

Area labels show which part of the system is involved: `area: frontend`, `area: backend`, `area: database`, `area: testing` and `area: documentation`. Tasks and acceptance tests are **sub-issues** of their user story, so each story shows its progress.

## Branches and pull requests

- `main` holds the release at the end of each sprint, and `develop` is the working branch.
- Each piece of work gets its own branch from `develop`, for example `feature/Sprint4/<name>/<topic>` or `fix/<topic>`.
- Work goes back into `develop` through a pull request that follows the template: related issues (`Closes #N`), summary, changes and testing. A teammate reviews it, and CI must pass before merging.

## Meetings and logs

- Meeting minutes for each sprint are in `docs/meeting_minutes/`.
- Each member keeps an AI usage log in `AI_logs/` and a contribution log in `Contribution_Logs/`.
