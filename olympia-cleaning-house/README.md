# Olympia Cleaning House

A booking website for a Melbourne house-cleaning business. Customers get a live price, check that their postcode is in the service area, and book online. The owner manages everything from an admin panel.

**Source code:** [muneeb1397/niazitechproject](https://github.com/muneeb1397/niazitechproject/tree/feature/olympia-cleaning-website) (branch `feature/olympia-cleaning-website`)

## Status

- Feature complete, with 43 passing automated tests.
- Images are placeholders and the site is not yet deployed.
- Client details (phone, email, ABN, social links, brand colours) are placeholders set through environment variables.

## Features

- **8-step booking flow** with live pricing. Prices are in AUD, and regular cleaning is $57/hr.
- **Melbourne postcode check** against a configurable service-area list (`data/melbourne-postcodes.json`).
- **Server-side price calculation**, so the browser cannot change the price.
- **Emails** to the customer and the owner. Without SMTP configured, emails are logged to the console and saved to `data/outbox/`.
- **Admin panel** to view, edit and cancel bookings, change prices and extras, block dates, and read contact messages.
- **Optional Stripe payments**, behind a feature flag that is off by default (`STRIPE_ENABLED=false`).
- **SEO** support and public pages for services, about, contact, privacy and terms.
- **Dockerfile** for deployment, with guides for Docker, Render, Railway and a VPS.

## Tech stack

| Area | Technology |
| --- | --- |
| Runtime | Node.js 22 |
| Server | Express |
| Views | EJS, vanilla CSS and JavaScript |
| Database | SQLite (better-sqlite3) |
| Email | nodemailer |
| Payments | Stripe (optional) |
| Tests | Node test suite in `tests/` (43 tests) |
| Packaging | Docker |

## Architecture

- `src/routes/`: public pages, booking API and admin routes.
- `src/services/`: bookings, pricing and area checks, email, payments, site settings.
- `src/views/`: EJS templates, including the admin views.
- `config/site.js`: client details and service prices, read from `.env`.

## Run it locally

```
git clone -b feature/olympia-cleaning-website https://github.com/muneeb1397/niazitechproject.git
cd niazitechproject
cp .env.example .env
npm install
npm run seed
npm start     # http://localhost:3000
npm test
```

The admin panel is at `/admin/login`, using `ADMIN_EMAIL` and `ADMIN_PASSWORD` from `.env`.

## Documentation in the source repo

- `docs/ADMIN-GUIDE.md`: managing bookings, prices, blocked dates and messages.
- `docs/DEPLOY.md`: Docker, Render, Railway, VPS, staging and domain.
- `docs/PAYMENTS.md`: the Stripe flag.
- `docs/IMAGES.md`: placeholder images and stock sources.
- `docs/LOGOS.md`: the two logo options.
- `docs/OPEN-QUESTIONS.md`: client questions mapped to settings.
