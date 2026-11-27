# Pime Engineering — website, Accounts and Site Editor

Everything lives in this one repo and is plain static HTML/CSS/JS (no build
step). Vercel deploys it as-is.

- `/` — public marketing site (`index.html`, `images/`)
- `/work/<product>/` — one page per product group (shafts-gears, pumps-impellers,
  hydraulics, conveyor-pulleys), so each can be found on Google. Shared styles
  live in `assets/site.css`; `sitemap.xml` lists the pages and photos.
- `/accounts` — private bookkeeping app (invoices, receipts, expenses,
  ledger, trial balance, income statement, balance sheet)
- `/admin` — private Site Content Editor (logo, hero, about, services,
  why-us, gallery photos)

`/accounts` and `/admin` share one login (Supabase Auth). They are kept out
of search engines via `robots.txt`.

## Backend: Supabase

One Supabase project provides the database, login and image storage.

- `supabase/migrations/0001_init.sql` — Accounts tables (journal, invoices,
  receipts, expenses, settings), locked to logged-in users by Row Level
  Security.
- Site editor tables: `site_content` (editable text and image URLs) and
  `gallery_items` (portfolio photos), plus a public storage bucket
  `site-images`. Anyone can read them; only a logged-in user can change them.
- The Supabase URL and anon key sit in the HTML files. That is by design:
  the anon key is public, and access is protected by Row Level Security and
  the login.

### Logins

Create users in Supabase: Authentication -> Users -> Add user (tick Auto
Confirm User). **Never write passwords in this repository.** To change a
password, use the same Users screen.

## Deploying

1. Push to GitHub (`git add .`, `git commit`, `git push`).
2. Vercel redeploys automatically on every push to `main`.
3. Domain: Vercel project -> Settings -> Domains.

## Keeping Supabase awake

Supabase's free tier pauses a project after about a week of no activity.
`.github/workflows/keepalive.yml` pings the database every 3 days. If the
project is ever paused, restore it from the Supabase dashboard.

## Editing the website

Log in at `/admin` and press **Save changes** — edits go live straight away,
no code needed. You can change:

- logo, hero headline/photo/captions, About text and photo
- services, "What we make & repair" cards, "How we work" steps, "Why choose us"
- FAQ questions and answers
- contact details (phone, email, address, registration number) — updated
  everywhere on the site at once
- gallery photos: add (several at once), replace, retitle, re-categorise,
  reorder, delete

Photos are shrunk automatically before upload. If a list is emptied, the site
falls back to the text built into `index.html`. Section headings, the footer
link columns and the SEO/search markup are still edited in `index.html`.

## Notes on Accounts

- Every invoice, receipt and expense posts a balanced double-entry journal
  entry; the Ledger, Trial Balance, Income Statement and Balance Sheet are
  computed live from that journal.
- VAT is off by default; turn it on in Accounts -> Settings.
- Company details and the chart of accounts are in `accounts/index.html`
  (search for `COMPANY` and `CHART`).
