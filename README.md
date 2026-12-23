# ScanPick website

The website and license backend for ScanPick, self-hosted wave-picking software for small warehouses.

This repository holds the marketing site and the Cloudflare Worker that sells and issues licenses. The ScanPick server and mobile app are not in this repository.

## What it does

- **Site.** One landing page with features, a how-it-works section, pricing and an FAQ, plus sign-in, an account page, and the terms, privacy policy and EULA.
- **Checkout.** A signed-in visitor picks a plan and a monthly or annual price. The Worker creates a Stripe Checkout session for a one-time payment and sends the visitor to it.
- **Licenses.** Stripe calls a webhook when the payment completes. The Worker checks Stripe's signature, creates a license in Keygen or upgrades the visitor's trial license, and emails the key with Resend.
- **Trials.** A signed-in visitor can start a 14-day trial license. A second request returns the same license.
- **Account.** The account page lists the visitor's licenses, with a button to copy each key.
- **Renewal reminders.** A daily cron job finds licenses that expire soon and sends an email 30, 14 and 7 days before expiry. A KV namespace records what was sent, to keep a reminder from going out twice. If the KV read fails, the Worker sends the reminder anyway.

The site copy in `src/content.ts` describes the product itself: wave management, barcode scanning with the phone camera, offline scan queuing and PIN sign-in for workers.

## Stack

| Part | Built with |
| --- | --- |
| Site | React 19, React Router 7, TypeScript, Vite 6, Tailwind CSS 4, Framer Motion |
| Sign-in | Clerk |
| Hosting | Cloudflare Workers with static assets, one KV namespace, one cron trigger |
| Payments | Stripe Checkout |
| Licensing | Keygen |
| Email | Resend |

## API

`src/worker.ts` answers these routes and serves the built site for every other path.

| Route | Method | What it does |
| --- | --- | --- |
| `/api/create-checkout-session` | POST | Creates a Stripe Checkout session and returns its URL. |
| `/api/create-trial-license` | POST | Creates a 14-day trial license in Keygen, or returns the existing one. |
| `/api/stripe-webhook` | POST | Checks Stripe's signature, then creates the license and sends the email. |
| `/api/verify-license` | GET | Looks up a license by key, license id or Checkout session id. |
| `/api/licenses` | GET | Lists the licenses for a user id. |

## Layout

```
src/worker.ts              The Worker: API routes, webhook and cron job
src/variants/VariantD.tsx  The landing page
src/pages/                 Account, sign-in, sign-up and legal pages
src/components/            Navigation, footer, thank-you page, legal page layout
src/content.ts             Site copy, plans and prices
legal/                     Terms, privacy policy and EULA in Markdown
wrangler.jsonc             Worker config: assets, vars, cron and KV
```

## Run it locally

You need Node 22 and [pnpm](https://pnpm.io/installation).

```sh
pnpm install
pnpm dev            # the site, on http://localhost:5173
pnpm dev:wrangler   # the Worker, on http://localhost:8787
```

Run both. Vite forwards `/api` requests to the Worker.

## Configuration

The site needs one value at build time, in `.env`:

- `VITE_CLERK_PUBLISHABLE_KEY`

The Worker needs five secrets. Set them with `npx wrangler secret put <NAME>`, or put them in `.dev.vars` for local runs:

- `STRIPE_SECRET_KEY`
- `STRIPE_WEBHOOK_SECRET`
- `KEYGEN_ACCOUNT_ID`
- `KEYGEN_ADMIN_TOKEN`
- `RESEND_API_KEY`

`wrangler.jsonc` holds the rest: six `STRIPE_PRICE_ID_*` vars, four `KEYGEN_POLICY_ID_*` vars, and the `RENEWAL_REMINDER_KV` namespace. The ids in `wrangler.jsonc` and `src/content.ts` belong to the ScanPick accounts. Replace them with your own.

## Deploy

```sh
pnpm run deploy
```

This builds the site and runs `wrangler deploy`. The workflow in `.github/workflows/deploy.yml` runs on each push to `main`. It currently fails at its install step: it runs `npm ci`, and `package-lock.json` is out of date with `package.json`.
