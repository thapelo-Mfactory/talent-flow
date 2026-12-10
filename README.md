# MFactory Talent Flow – Customer Demonstration Edition

Prototype of the Automated Internship and Learner Management System for the Technology Innovation Agency (TIA).

## How to run
Open `index.html` in a modern browser (Chrome, Edge, Firefox or Safari). No installation, server or internet connection is needed.

## Sign in
There is no in-app role switcher. To change user, choose Sign out in the user menu and sign in with another account. Data created in one account (for example a submitted timesheet) is visible to the next account until the page is refreshed.

Password for every account: `Demo@2027`. The part of the email before the @ also works as the username.

| Role | Username |
|---|---|
| TIA Programme Administrator | jane.mokoena@tia.example |
| Applicant | kagiso.phiri@mail.example |
| Intern or Learner | sipho.dlamini@mail.example |
| Host Organisation | refilwe.dube@ubuntu-eng.example |
| Mentor | t.modubu@ubuntu-eng.example |
| Recruitment Panel | lindiwe.sedibe@tia.example |
| Finance Officer | daniel.pillay@tia.example |
| Monitoring and Evaluation Officer | palesa.nkosi@tia.example |
| SETA or Funding Partner | thandi.radebe@merseta.example |
| TIA Management | nthabiseng.mahlangu@tia.example |

## What this edition limits
- The System Administrator role and the Administration module (users, permissions, audit log) are removed.
- ID numbers and banking details are masked for every role.
- The reset control is hidden. Nothing is saved between sessions, so every browser refresh restarts the demonstration from the same starting data.
- There is no role switcher, so each role is only reachable by signing in with its own account.

## Folder structure
- `index.html` – application shell
- `css/styles.css` – theme and layout (colour tokens are at the top of the file)
- `js/app.js` – mock data, role definitions, screens and workflows
- `assets/logo.png` – official MFactory logo
- `assets/login-photo.jpg` – login page photograph

## Notes
- All data is fictional and stored in the browser (local storage) only.
- The Smart Desk, e-signature, document upload, payroll export and payment features are simulated. No live integrations exist.
- CSV exports open in a window for copying.
