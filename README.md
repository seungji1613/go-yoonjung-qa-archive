# GO YOONJUNG Q&A ARCHIVE — secure starter

## What this version does
- Password-based sign-in backed by Supabase Auth (not a password stored in the page).
- One shared read-only account for visitors; one separate admin account for you.
- Database Row Level Security: authenticated users can read; only `app_metadata.role=admin` can insert/update/delete.
- Admin-only manual entry, editing, deletion, CSV import and export.
- Pink responsive design, search, category and date sorting.

## Setup required before it is a live site
This is a deployable project starter, not yet a published URL. You need your own Supabase and Vercel accounts.

### 1) Supabase
1. Create a Supabase project.
2. Open SQL Editor and run `supabase/schema.sql`.
3. In Authentication > Users, create:
   - one admin user with your own email and a strong password;
   - one read-only visitor user with email `reader@example.com` and a strong shared viewing password.
   Disable public sign-ups in Authentication settings.
4. In SQL Editor, replace `jangsj1613@naver.com` in the final UPDATE statement with your admin email and run that UPDATE. Check that the admin user's `app_metadata` contains `{"role":"admin"}`.
6. Copy Project URL and anon/public key from Project Settings > API.

### 2) Configure the site
Open `index.html` and replace:
- `https://cveuzwwtiqxibgsgiluv.supabase.co`
- `sb_publishable__L8BuUjEGrQQUfOkUSlYiQ_8I0DZA3Q`

The anon/public key is intended for browser use; never put a Supabase service-role key in this file.

### 3) Deploy with Vercel
1. Upload this project to a private GitHub repository.
2. Import the repository in Vercel and deploy the project (static site; root directory).
3. Use the generated HTTPS URL as the archive address.

## Security notes
- Visitors sign in using the shared read-only password. Do not share the admin password.
- The database enforces admin-only writes even if someone edits the page's JavaScript.
- The site URL itself is not hidden; the login wall protects archive data.
- Because the reader login is shared, anyone who knows that password can read the archive. Rotate it if it is shared beyond the intended fan community.
- Do not expose service-role keys. Use only the anon/public key in frontend code.
- If you later want separate visitor accounts or password-reset flows, adjust the auth setup accordingly.

## CSV format
Header row: `date,category,question,answer,source`
`question` and `answer` are required. UTF-8 CSV is recommended.
