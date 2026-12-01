# Project Strike — Supabase tactical FPS

This repository contains the browser FPS prototype using Supabase Anonymous Auth and Realtime Presence.

## Supabase setup
1. Open your project at https://supabase.com/dashboard.
2. Enable **Anonymous Sign-Ins** in Authentication settings.
3. Copy the **Project URL** and **publishable key** (or legacy anon key) from Project Settings → API.
4. Edit `public/index.html`: replace the two placeholder values near the top of the module script.
5. Never put a Supabase service-role/secret key in browser code.

## Deploy with Netlify
1. Sign in at https://app.netlify.com/.
2. Choose **Add new site → Import an existing project → GitHub**.
3. Authorize Netlify to access the `rah169/foot` repository.
4. Set **Base directory** blank, **Build command** blank, and **Publish directory** to `public`.
5. Click **Deploy**. Netlify will provide a public URL.
6. In Netlify site settings, enable automatic deploys from the `main` branch (the default for Git-connected sites).

Every commit pushed to `main` will trigger a new Netlify deployment automatically. You will not need to upload the site again.

## Controls
WASD move · Mouse aim · Left click fire · Shift sprint · Space jump · Tab scoreboard · Esc release mouse.

## Prototype limitations
Realtime Presence synchronizes temporary player positions; it is not a persistent player database. Shooting currently provides target-hit feedback only. Trusted health, damage, eliminations, respawns, scorekeeping, and anti-cheat are not implemented. Do not treat this prototype as a competitive-ready shooter.
