# O.O. Paul Book Lovers' Readers Community

**Tagline:** Connecting Authors, Books and Readers Worldwide.  
**Founder & Organizer:** O.O. Paul (`contact.oopaul.meetup@gmail.com`)

## Architecture Overview
- **Framework:** Next.js 16 (App Router, TypeScript, Server Components)
- **Styling:** Tailwind CSS v4 with official literary palette (`#651D32` Deep Burgundy, `#F8F3EA` Warm Ivory, `#C6A15B` Elegant Gold, `#182334` Deep Navy, `#FFFFFF` White, `#F2F2F2` Soft Grey)
- **Database:** Prisma ORM + SQLite (`prisma/dev.db`, PostgreSQL-ready schema)
- **Authentication & RBAC:** `bcryptjs` password hashing + `jose` HttpOnly JWT sessions + optional Google OAuth 2.0 + role-based access (`OWNER`, `ADMIN`, `EDITOR`, `MODERATOR`, `MEMBER`)

## Local Setup & Commands
```bash
npm install
npx prisma db push
npx prisma generate
npx tsx prisma/seed.ts
npm run dev
```

## Official Owner Account (Seeded)
- **Email:** `contact.oopaul.meetup@gmail.com`
- **Password:** `OOPaulOwner!2026` *(change immediately upon production deployment)*
- **Role:** `OWNER`

## Demonstration Data Transparency
Seeded demonstration profiles, books, features, events, discussions, and sample reviews are flagged with `isDemo: true`. From the Owner's **Administrator Portal** (`/admin`), O.O. Paul can click **Purge Demo Content** at any time to clear all demonstration entries before public launch while retaining official site content and FAQs.

## Optional Production Integrations (`.env`)
- `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM`: Enables real outbound email delivery via Nodemailer (all emails are also recorded in the `EmailOutbox` audit log in `/admin`).
- `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`: Enables Google Sign-In (`/api/auth/google`).
- `STRIPE_SECRET_KEY`: Enables Stripe Checkout for strictly optional voluntary author contributions.
- `ZOOM_ACCOUNT_ID`, `ZOOM_CLIENT_ID`, `ZOOM_CLIENT_SECRET`: Video meeting integration credentials.
