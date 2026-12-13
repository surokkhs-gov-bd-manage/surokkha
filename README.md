# Surokkha — Nikahnama form

A standalone Bengali Nikahnama form with local autosave, JSON import/export, print/PDF, and optional Supabase cloud backup.

## Run locally

Open `index.html` in a modern browser, or serve this folder with any static web server. The form itself and local JSON backup work without Supabase. Tailwind, Supabase JS, and Bengali fonts are loaded from their CDNs.

## Configure Supabase login and private records

1. Create a Supabase project and enable **Authentication → Providers → Email**. Set the email-confirmation behavior you want in the Supabase Auth settings.
2. In the app, open **Supabase-এ সেভ / তালিকা**, enter the project's URL and **publishable/anon public key**, then connect. Never paste a `service_role` or secret key into this browser app.
3. Open **SQL টেবিল কোড দেখুন**, copy the SQL, and run it in the project's SQL Editor. It creates `nikahnama_records` with row-level security (RLS) so authenticated users can only access records whose `user_id` is their own.
4. Sign up or log in with email/password. Upload a form, then use **JSON ডাউনলোড** beside a saved record to download a full JSON backup of that record.

The browser stores the Supabase project configuration and the Supabase Auth session in local storage. The user's password is not stored by the app. The public key is intended for browser use; security depends on the RLS policy, so do not replace it with a service-role key or disable RLS.

If upgrading from an older version that allowed public database access, run the new SQL. Old rows have no authenticated owner and are deliberately not exposed to any account; export/migrate them through a trusted admin process if they must be retained. A static client-only app cannot assign legacy rows securely on behalf of a user.
