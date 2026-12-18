# PlaceTrack360

Placement preparation and progress tracking workspace. The existing single-page interface is retained, with Supabase authentication and cloud workspace persistence added.

## Stack
- HTML, Tailwind CSS CDN and vanilla JavaScript
- Supabase Auth for account registration and login
- Supabase PostgreSQL JSONB workspace storage
- Row Level Security (RLS) so each user can access only their own workspace

## Supabase setup
1. Open the Supabase project dashboard.
2. Open **SQL Editor**, create a new query, paste `supabase/schema.sql`, and run it.
3. Confirm `user_workspaces` exists and RLS is enabled.
4. Confirm Email is enabled under **Authentication → Providers**.
5. If email confirmation is enabled, new users must confirm their email before logging in.

The browser config is in `supabase-config.js`. It contains only the project URL and publishable key. Never put a Supabase Secret key or `service_role` key in this repository or browser code.

## Run locally
Serve `index.html` over HTTP (for example, with VS Code Live Server). Avoid opening it as a `file://` URL.

## Deploy on Vercel
1. Import `Chitrita189/PlaceTrack360` from GitHub into Vercel.
2. Select branch `full-stack-integration` for the initial preview.
3. Choose **Other** as the framework preset; leave build and output commands empty.
4. Deploy. Add the deployed domain to Supabase **Authentication → URL Configuration → Redirect URLs** if using confirmation or recovery links.

## Data migration
After sign-in, the app loads the user's cloud workspace. If none exists, it migrates that email's existing local browser workspace once and uploads it. A local cache remains for convenience; Supabase is the shared source of truth across browsers and devices. Passwords are handled by Supabase Auth and are not stored by this app in local storage.
