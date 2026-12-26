# ESCAPE IN 60

A responsive, browser-based maze arcade game built with HTML, CSS and vanilla JavaScript. No build step or package installation is required.

## Run locally

Because the project uses JavaScript ES modules, serve the folder over HTTP (not `file://`). For example:

```bash
python -m http.server 8000
```

Open `http://localhost:8000`.

## Controls

- Desktop: Arrow keys or WASD.
- Mobile: on-screen directional pad.
- Collect the key, then reach the exit before 60 seconds.

## Features

- Randomized depth-first-search perfect mazes, with BFS distance checks for key and exit placement.
- Seven cosmetic character choices with identical movement.
- 60-second elapsed-time clock, move count, collision checks, key and exit state.
- Web Audio API sound effects with mute toggle.
- Responsive layout and touch controls.
- Top-10 local leaderboard fallback.

## Supabase leaderboard

The game works without Supabase and labels its leaderboard **LOCAL DEMO**. To connect a shared leaderboard:

1. Create a Supabase project.
2. Run `supabase-schema.sql` in the SQL Editor.
3. Create an Edge Function for score submissions. Keep the service-role key in the function's server-side secrets only. Validate a signed, short-lived run token and the maze/run result server-side before inserting a completed score. Add rate limiting and nickname moderation.
4. Deploy an Edge Function named `submit-run` that validates each run and inserts it using the service role key held in server-side secrets. The browser calls `/functions/v1/submit-run`; the function must reject malformed, replayed or implausible scores.
5. In `index.html`, before `js/main.js`, define the public project URL and anon key:

```html
<script>
  window.ESCAPE60_SUPABASE_URL = 'https://YOUR_PROJECT.supabase.co';
  window.ESCAPE60_SUPABASE_ANON_KEY = 'YOUR_PUBLIC_ANON_KEY';
</script>
```

6. The client reads completed rows through PostgREST and submits to the `submit-run` Edge Function. Until that function is deployed, submissions fall back to local storage. The schema deliberately has no public insert policy.

The anon key is intended to be public and is protected by RLS. Never expose the `service_role` key.

## Deploy to GitHub Pages

1. Create a GitHub repository named `escape-in-60`.
2. Push the contents of this folder to the repository root.
3. Open **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
4. Your game will be available at `https://YOUR_USERNAME.github.io/escape-in-60/` after GitHub Pages finishes publishing.

## Project map

- `index.html` — screens and app shell
- `css/style.css` — responsive visual system and animations
- `js/main.js` — screen flow, input wiring and UI updates
- `js/maze.js` — DFS maze generation and BFS distances
- `js/player.js` — grid movement state
- `js/game.js` — game loop, drawing, collisions and win/loss
- `js/audio.js` — optional synthesized sound effects
- `js/leaderboard.js` — Supabase read / local fallback
- `supabase-schema.sql` — leaderboard schema and read-only public RLS

## Event operations notes

- Test on the actual venue Wi-Fi and mobile devices before the event.
- Use a dedicated kiosk browser tab and disable sleep/auto-lock on the host device.
- The local fallback is per browser/device, not a shared leaderboard. Do not describe it as global.
- For a public event, deploy the Edge Function validation before enabling shared submissions. Browser-only scores are not tamper-proof.
