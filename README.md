# ClassPilot v0.1

A responsive, multilingual first working prototype for private tutors and coaching centres.

## Included
- English, Bengali and Hindi interface
- Add, edit, search and delete student profiles
- Daily attendance register
- Monthly fee balance and payment records
- Dashboard summaries
- JSON backup export
- Responsive layout and basic PWA/offline shell

## Run
Open `index.html` in a modern browser. For install/offline support, serve the folder over HTTPS or localhost (for example, use GitHub Pages).

## Important prototype limitations
- Data is stored in browser `localStorage` on one device only.
- There is no user login, cloud sync, multi-teacher access, automated WhatsApp/SMS, payment gateway or admin server.
- This prototype is not ready for storing sensitive real student records, especially children's data.
- JSON export is a local backup, not a secure cloud backup.
- No subscription or revenue system is enabled.

## Before commercial launch
Implement authenticated accounts, tenant-level data isolation, role-based access, secure database rules, encryption in transit, backups, deletion/export workflows, consent and privacy notices, audit logs, payment integration, and security testing. Use synthetic/demo data during testing.

## Suggested production architecture
- Frontend: Flutter or responsive web app
- Auth: Firebase Authentication or Supabase Auth
- Database: Firestore or PostgreSQL with strict row-level security
- Backend: Cloud Functions / server-side API for billing and privileged operations
- Payments: a compliant subscription checkout provider for web; Google Play Billing for digital subscriptions sold inside a Play-distributed Android app
- Monitoring: error reporting, uptime monitoring and audit logging

## Business validation
Pilot with 5 tutors/coaching centres. Measure weekly active usage, time saved, fee-record accuracy, and willingness to pay. Test ₹299 and ₹599 monthly plans before scaling.
