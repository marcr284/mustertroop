# Muster Troop pilot: web copy for Vercel

This folder is a static site. It needs no build step.

## What's in it

- `index.html`: Muster Troop, connected to the Supabase project "muster".
- `config.js`: the Supabase project address and publishable key. The key is meant to be public; Row Level Security protects the data.
- `vercel.json`: security headers, a strict content policy, and no search indexing.
- `vendor/`: pdf-lib and supabase-js, served from your own site instead of a CDN.
- `forms/`: the four VA PDF forms Muster prefills.
- `robots.txt`: blocks search engines.
- `favicon.svg`, `apple-touch-icon.png`: the Muster Troop patch as the browser-tab and home-screen icon.

## How it behaves

- **Invite-only.** Nothing but the sign-in page works until someone signs in, and there is no "Create account" option.
- **Invitations.** An invited tester opens the email link, adds their name, and sets a password of at least 12 characters. Two-factor with an authenticator app is optional for veterans.
- **What's stored online.** The only case details sent to Supabase are:
  - the label and situation;
  - branch, component, entry and discharge dates, discharge type;
  - job family and MOS, duties;
  - combat status, service locations, awards;
  - intent-to-file date;
  - progress flags.
- **What stays on the device.** Symptoms, diagnoses, ratings, medicines, statements and impact answers never leave the device.
- **Feedback.** Pilot feedback and "Report an error" go to the `feedback` table.
- **Removed from this copy.** The internal Build plan page and the AI helper.

## Deploy (no terminal): GitHub + Vercel

1. In GitHub, create a **private** repository named `muster-pilot`. Choose "uploading an existing file" and drag in everything from this folder, keeping the `forms` and `vendor` folders. Then commit.
2. In Vercel, go to **Add New → Project** and import `muster-pilot`.
   - Framework preset: **Other**.
   - Build command: leave empty.
   - Output directory: `.`
3. Click **Deploy**. Note the address, for example `https://muster-pilot.vercel.app`.

## After the first deploy

1. In Supabase, go to **Authentication → URL Configuration**:
   - Set **Site URL** to the Vercel address.
   - Add the Vercel address to **Redirect URLs**.
2. **Email.** Supabase's built-in email only delivers to members of your Supabase team. Before inviting testers, choose one:
   - Add custom SMTP in **Authentication → Emails → SMTP Settings**. Resend's free tier works.
   - Or, for a small group: **Authentication → Users → Add user → Create new user** with "Auto confirm" checked. Give each tester a temporary password by phone, and ask them to change it under **Account → Change password**.
3. **Invite.** Go to **Authentication → Users → Invite user** and enter one tester at a time.

## Updating

When Muster changes, rebuild `index.html` with `build.py`, upload the new file to the repository, and Vercel redeploys on its own.
