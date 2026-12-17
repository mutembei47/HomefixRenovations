# Homefix Renovations — Supabase setup

## What is included
- `index.html`: existing public website, with the supplied work email, lead submission, consent and Turnstile fields, privacy page, and live rates loading.
- `admin.html`: password sign-in, lead list/status/notes, and rate editor at `/admin`.
- `homefix-config.js`: public Supabase URL/anon key and Turnstile site key placeholders. This file contains no secrets.
- `supabase/migration.sql`: `leads` and `rates` tables, RLS/grants/policies, and migration of the existing estimator rate schedule. No demo leads are inserted.
- `supabase/functions/create-lead/index.ts`: verifies Turnstile, stores a lead, and sends a Resend notification to mutembeiofficial@gmail.com.
- `_redirects`: Netlify routes `/admin` to `admin.html` and clean website routes to the SPA.

## Required account setup (not performed from this code package)
1. Create a Supabase project. In Authentication > Users, create the admin user `mutembeiofficial@gmail.com` and set a strong password. Enable email/password sign-in. The SQL policies restrict admin data access to JWTs whose email matches this address.
2. In Supabase SQL Editor, run `supabase/migration.sql` once. It imports the existing 22 estimator item rates into `rates`; it creates no sample leads.
3. In `homefix-config.js`, replace `YOUR_SUPABASE_PROJECT_URL`, `YOUR_SUPABASE_ANON_KEY`, and `YOUR_CLOUDFLARE_TURNSTILE_SITE_KEY` with the project URL, anon/publishable key, and Turnstile site key. This file is public; never put service-role or Resend secrets in it.
4. In Cloudflare Turnstile, create a widget for the live website hostname(s) and use its site key above. Add `TURNSTILE_SECRET_KEY` to Supabase Edge Function secrets.
5. In Resend, create an API key. Verify a sending domain and set `RESEND_API_KEY` and `RESEND_FROM_EMAIL` (for example `Homefix Website <leads@your-verified-domain>`). The default Resend test sender may only deliver to an account-verified recipient until a domain is verified.
6. Deploy the function from this folder with the Supabase CLI: `supabase functions deploy create-lead --no-verify-jwt`. Set Edge Function secrets: `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `TURNSTILE_SECRET_KEY`, `RESEND_API_KEY`, and `RESEND_FROM_EMAIL`. The service-role key must remain only in Supabase secrets.
7. Deploy the contents of this folder to the site's web root. Keep `index.html`, `admin.html`, `homefix-config.js`, `_redirects`, and `supabase/` in the expected paths. The `/admin` rewrite shown here is for Netlify; configure an equivalent rewrite on other hosts.
8. Sign in at `https://YOUR-DOMAIN/admin`. Test one estimator lead and one contact lead. Confirm both appear in the admin screen and email notifications arrive. Delete any test leads created during testing.

## Security notes
- Public browser code calls the Edge Function. The function validates the Turnstile token and inserts with the service-role key. The anon role has INSERT permission only on `leads`; it has no SELECT/UPDATE permission. Authenticated access is restricted by RLS to the admin email.
- Rates are publicly readable only when active. Only the authorised admin can manage them.
- The form opens WhatsApp after the Edge Function confirms the lead was stored. If backend configuration is incomplete or the security check fails, the form displays an error rather than silently losing the enquiry.
- This is a prepared integration, not a live-connected Supabase project. The account-specific keys, admin user, Resend sender verification, migration and function deployment must be completed before production use.
