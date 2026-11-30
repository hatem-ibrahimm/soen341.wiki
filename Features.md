# Features

## Sprint 1: Accounts and profiles

- **Registration and login:** sign up with an email and password. Passwords need at least 8 characters, with a letter and a number. A duplicate email is rejected, and wrong credentials show an error.
- **Profile management:** view and edit your name, contact details and professional information.

## Sprint 2: Profiles, job search and applications

- **Full profile:** about section, work experience, education, skills and a profile picture.
- **Resumes:** upload, replace, view and delete PDF or Word resumes, up to 5 MB.
- **Job search:** keyword search with location, category and salary filters, and a job details page.
- **Applying:** contact details are pre-filled from the profile. Choose a resume, add an optional cover letter, and get a confirmation number. You cannot apply twice to the same job.
- **Application tracking:** every application, filterable by status (Applied, Under Review, Interview, Offered, Rejected), with a progress tracker.

## Sprint 3: Recruiters, notifications and analytics

- **Recruiter sign-up:** choose job seeker or recruiter when registering, and give a company name.
- **Recruiter dashboard:** create, edit, publish, close and archive postings, and set an application deadline. Archived postings disappear from job search.
- **Applicant review:** see who applied to each posting, filter by status, open the applicant's profile and resume, and update their status.
- **Notifications:** in-app notifications with an unread count, plus optional email, for new applications, status changes and interview invitations.
- **Analytics dashboard:** total applications, reply rate, breakdown by status, applications per week, and the full status history of each application.
- **Interviews and deadlines:** recruiters set application deadlines and schedule interviews, and the candidate is notified of the invitation.
- **AI resume feedback:** strengths, areas to improve and recommendations for your uploaded resume.

## Sprint 4: AI matching and interview coordination

- **AI job matching:** up to 5 published jobs ranked by how well they fit your profile and resume. Each match shows a score, why it fits, the skills you have and the skills you are missing.
- **Interview coordination:** the recruiter proposes interview times, the candidate confirms one, and both can message each other about it. Both are notified at each step.
- **AI resume feedback, finished:** better handling of empty, oversized, corrupted and password-protected files. Feedback is saved.

## Demo accounts

Run `npm run dev:mock` in `frontend/` to try every page with sample data and no backend.
