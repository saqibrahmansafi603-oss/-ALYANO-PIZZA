# Restaurant Pro
A first MVP for ALYANO PIZZA & GRILL. See [Pashto setup guide](README-PASHTO.md).

## Stack
React + Vite + TypeScript, Supabase client, Netlify deployment.

## Local development
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
```

The app has a local-browser demo mode when Supabase environment variables are not configured. For shared multi-device ordering, configure Supabase using `supabase/schema.sql` and the Pashto guide. Staff authentication and production hardening are still required before real commercial use.
