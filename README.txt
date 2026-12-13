# TECHQ PWA

## What's included
- Responsive installable web app (PWA)
- Local teacher screen lock
- 40 editable starter student records
- Student search and parent contact fields
- Daily attendance with present/absent and bulk actions
- Subject-wise marks for the 8 supplied subjects
- Homework/assignment tracking
- Class ranking, attendance percentages, individual report cards
- CSV export (opens in Excel/Sheets), browser print-to-PDF, JSON backup/restore
- Offline app shell through a service worker

## Deploy
Upload the contents of this folder to a static HTTPS host. The site must be served from HTTPS for PWA installation and service worker support. Keep `index.html`, `manifest.webmanifest`, `sw.js`, and `icon.svg` together in the published root.

## Important limitations
This first version stores data in localStorage on one browser/device. It does not sync between phones, provide encrypted storage, or implement secure server-side teacher authentication. The password is only a local screen lock. Do not enter highly sensitive student information until a secure backend and privacy controls are added. Export a JSON backup regularly.
