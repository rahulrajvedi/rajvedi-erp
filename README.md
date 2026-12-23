# Rajvedi ERP — Coaching Management ERP & Bihar Student Discovery Portal

A plug-and-play Coaching Management ERP and locality-wise Student Discovery Portal built for Bihar's local coaching institutes, featuring QR attendance with a 5-day fee buffer and auto-blocking, Facebook-style Coaching Page Studio, role-based access, and automated Firebase Hosting deployments via GitHub Actions.

**Live Demo:** https://rajvedi-erp.web.app

## Key Features

- **Plug-and-Play Coaching Setup:** Create coaching profiles with logo, cover banner, classes, monthly fees, and Gmail-linked cloud persistence.
- **Student Registration & Printable QR ID Cards:** Register students with photo, father's name, roll number, address, and auto-generated QR code ID cards.
- **QR Attendance, 5-Day Buffer & Auto-Block:** Mark attendance via camera scan or quick tap; pending fees trigger a 5-day buffer with WhatsApp reminders and automatic entry blocking after 5 days.
- **Fee Ledger & Receipts:** Track Cash/UPI/Bank payments, unblock access automatically, and generate printable receipts.
- **WhatsApp Reminder & Notes Hub:** Send 1-click Hinglish/English fee reminders and share batch notes with WhatsApp groups.
- **Bihar Student Discovery Portal (38 Districts):** Locality-based search (`State -> District -> Sub-District -> Panchayat`) with merit-based Top 5 ranking (featuring **DAKSH ACADEMY** at Bagahi Chowk, Jahangirpur, Motipur, Muzaffarpur), faculty/gallery research, free demo booking, and 1-click admission conversion.
- **Facebook-Style Coaching Page Studio:** Manage cover photo (with rotate/zoom/pan editing), logo, photo gallery (with lightbox & edit controls), posts/announcements, and reels.
- **Role-Based Access & Hidden Super Admin Vault:** Separate workflows for Coaching Staff/Teachers, Coaching Admins (inside ERP), and a hidden Super Admin owner vault for approvals, data locks, manual rank overrides, and credentials management.

## Tech Stack

- **Frontend:** HTML5, Tailwind CSS, JavaScript (ES6+), QRCode.js
- **Backend / Cloud:** Firebase Hosting, Firestore (with role-based rules & GitHub Actions CI/CD)
- **Automation:** GitHub Actions (`.github/workflows/firebase-hosting-merge.yml`) using GitHub Secrets (`FIREBASE_SERVICE_ACCOUNT_RAJWEDI_ERP`)

## Quick Start

1. **Live Web App:** Open https://rajvedi-erp.web.app
2. **Local Development:**
   ```bash
   git clone [https://github.com/rahulrajvedi/rajvedi-erp.git](https://github.com/rahulrajvedi/rajvedi-erp.git)
   cd rajvedi-erp
   git pull origin main
