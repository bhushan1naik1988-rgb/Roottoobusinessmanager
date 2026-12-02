# Roottoo Business Manager — starter MVP

Responsive React/Vite starter for a multi-business daily operations SaaS.

## Included
- Dashboard and daily activity list with local demo data
- Create and complete activities
- Customer directory and customer creation
- Business workspace label (demo/local only)
- Supabase email/password sign-in and registration screen when configured
- Netlify SPA configuration
- Initial Supabase schema and row-level security policies

## Run locally
1. Install Node.js 18+.
2. `npm install`
3. Copy `.env.example` to `.env` and set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.
4. `npm run dev`

## Supabase setup
Run `supabase/schema.sql` in the Supabase SQL Editor. The schema is a starting point; production onboarding still needs a trusted server-side workflow to create a workspace and its owner membership atomically. Never put a Supabase service-role key in frontend environment variables.

## Deploy to Netlify
Connect this folder/repository in Netlify. Build command: `npm run build`; publish directory: `dist`. Add the two `VITE_SUPABASE_*` environment variables in Netlify. The included `netlify.toml` handles SPA routing.

## Important MVP limitations
The current dashboard's tasks and customers are demo state in the browser and do not yet persist to Supabase. Employee invitation, workspace onboarding, billing, real database CRUD, email notifications, and subscription enforcement are next implementation steps. Do not use with real customer or employee data until those are implemented and security-tested.
