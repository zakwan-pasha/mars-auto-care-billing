# Mars Auto Care Billing Web Application

A Docker-based, mobile-friendly billing app for an auto care workshop, with owner and staff logins, quotation-to-bill workflow and WhatsApp sharing of PDF bills and Google review requests.

## What it does
- Owner and staff authentication with role-based access (staff never see costs or profit)
- Quotations that convert into numbered bills (QT-0001, MAC-0001)
- Payment tracking with dates, customer records and expense tracking
- Dashboard with billed, received, balance and profit figures
- Generates PDF bills and shares them via WhatsApp
- One-tap WhatsApp review request and location message for customers
- Change and reset passwords, editable shop details
- Installable on a phone as a PWA

## Tech stack
- Node.js (no external dependencies) and a JSON data store
- Docker and Docker Compose
- Caddy (automatic HTTPS)
- VPS hosting and DNS
- WhatsApp click-to-chat integration

## Setup overview
1. Install Docker and Docker Compose on the VPS.
2. Copy `.env.example` to `.env` and set your domain and a long random `SETUP_KEY`.
3. Create the data folder: `mkdir -p data && sudo chown 1000:1000 data`.
4. Run `docker compose up -d --build`.
5. Point your domain to the VPS using DNS, open the site and create the owner account with your setup key.

## Notes
- No real customer or billing data is included.
- Secrets and the `data/` folder are kept out of the repository.
- Passwords are hashed with scrypt, logins are rate limited, and daily backups are written to `data/backups/` (copy them off the server).
