# MMWPCB customer portal

A full-stack web app for an on-demand electronics manufacturer. Customers get an instant quote for a printed circuit board or another made-to-order part, upload their design files, pay, and then follow their orders and service requests. Staff use an admin portal to run the same orders from the other side.

## What customers can do

- **Get an instant quote** for standard, advanced, flexible and rigid-flex PCBs, PCB assembly and SMD stencils, plus CNC machining, 3D printing, injection molding, sheet metal and vacuum casting. Each product has its own option set (layers, thickness, finish, quantity and so on) that drives the price.
- **Upload design files** such as Gerber files with the quote.
- **Check out** from a cart and pay with PayPal, with prices shown in the customer's currency from live exchange rates.
- **Track orders and service requests**, including test-equipment services, from their account.
- **Sign in** with email and password, a one-time code sent by email, or Google.
- **Use the site in English, Spanish, French or Chinese.**

## What staff can do

An admin portal, open only to accounts with the ADMIN role, has a dashboard and pages to manage orders, service requests and users.

## How it is built

| Part | Tool |
|---|---|
| Front end and server routes | SvelteKit 2 with Svelte 4 and TypeScript |
| Styling | Tailwind CSS with daisyUI |
| API between browser and server | tRPC |
| Database | PostgreSQL through Prisma (schema split by area in `src/prisma/schema/`) |
| Sessions and sign-in | Lucia sessions, bcrypt password hashes, Google OAuth through arctic, one-time codes by email through nodemailer |
| Payments | PayPal server SDK |
| File storage | Supabase storage for uploaded design files |
| Translations | svelte-i18n, with strings in `src/lib/locales/` |

## Running it locally

You need Node.js, pnpm and a PostgreSQL database. Create a `.env` file in the project root first (see below); it must not be committed.

```bash
pnpm install
pnpm prisma db push   # creates the tables from src/prisma/schema
pnpm dev
```

| Variable | What it is for |
|---|---|
| `DATABASE_URL`, `DIRECT_URL` | PostgreSQL connection strings for Prisma |
| `BASE_URL` | The site's own address, used in redirects and emails |
| `ENV` | `DEV` for local development |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google sign-in |
| `OTP_EMAIL`, `OTP_PASSWORD` | The mailbox that sends one-time sign-in codes |
| `PAYPAL_CLIENT_ID`, `PAYPAL_CLIENT_SECRET` | PayPal payments |
| `EXCHANGE_RATE_API_KEY` | Live currency conversion |

`pnpm check` runs svelte-check, ESLint and Prettier.

## Current limits

- The PayPal client is set to PayPal's live environment in `src/lib/server/payment.ts`, so switch it to the sandbox before testing payments.
- The Supabase project address and its public key are written into `src/lib/client/supabase.ts` instead of being read from the environment.
- There are no automated tests yet, and the schema has no migration history, so `prisma db push` sets up the database.
