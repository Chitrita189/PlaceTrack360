# PlaceTrack360.

A placement-preparation and progress-tracking workspace for students.

## Live Website

https://placetrack360.vercel.app

## Features
- Dashboard and placement-readiness analytics
- DSA problem and topic-wise progress tracking
- Study planner and personal goals
- Technical projects and skills
- Mock interview and aptitude tracking
- Student profile
- Supabase email/password authentication
- Per-user cloud workspace persistence in PostgreSQL

## Technology
- HTML, Tailwind CSS CDN, vanilla JavaScript
- Supabase Auth
- Supabase PostgreSQL (JSONB)
- PostgreSQL Row Level Security (RLS)
- Vercel static hosting

## Repository structure
```
PlaceTrack360/
├── index.html
├── supabase-config.js
├── supabase/
│   └── schema.sql
├── vercel.json
└── README.md
```

## Supabase configuration
The Supabase project URL and publishable key are configured in `supabase-config.js`. A publishable key is designed for browser use; database access is restricted by RLS. Never add a Supabase Secret key or `service_role` key to frontend code or GitHub.

The database table and RLS policies are defined in `supabase/schema.sql`.

1. In Supabase, open **Authentication → Providers → Email** and ensure Email authentication is enabled.
2. Under **Authentication → URL Configuration**, set the production website as the Site URL.
3. Add the production website URL to the allowed Redirect URLs.
4. Email confirmation is currently disabled for the time-limited demonstration setup. Enable it before using the application with real users.

## Run locally
Serve the repository root with VS Code Live Server or another static HTTP server. Do not open `index.html` using a `file://` URL.

## Deploy
The project is deployed on Vercel from the `full-stack-integration` branch of `Chitrita189/PlaceTrack360`. The production website is linked above.

## Data persistence
After a user signs in, the application loads their workspace from Supabase. When a workspace does not yet exist, it attempts a one-time import from that email's legacy local browser data, then saves the workspace to Supabase. Changes are also cached locally for convenience and synchronized to the cloud. Passwords are managed by Supabase Auth and are not stored by the application in local storage.
