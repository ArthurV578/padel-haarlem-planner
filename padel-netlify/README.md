# Padel Planner — Netlify

Shared padel session planner (Peakz-style) with sign-ups stored in Netlify Blobs.

## Deploy (recommended: Git + continuous deploy)
1. Put this whole folder in a GitHub repo (push it).
2. Netlify → "Add new project" → "Import an existing project" → pick the repo.
3. Build command: leave empty. Publish directory: `public`. Functions: auto-detected (`netlify/functions`).
4. Deploy. Every git push redeploys automatically.

## Deploy (CLI, no Git)
    npm i -g netlify-cli
    cd padel-netlify
    netlify deploy --build --prod

## How it works
- `public/index.html` — the app. Your name is stored in localStorage (per device).
- `netlify/functions/store.mjs` — reads/writes shared data (sessions + availability)
  to Netlify Blobs, exposed at `/api/store`.
- Everyone who opens the site shares the same sessions and availability.

## Notes
- Free tier is enough for a friend group.
- Drag-and-drop deploy is NOT recommended here: it won't install @netlify/blobs
  or bundle the function. Use Git or the CLI so Netlify runs the build.
