
GameBoost Tools — Vercel Ready (Full version)

How to deploy (very quick):
1. Go to https://vercel.com/new
2. Drag & drop this project folder (or connect GitHub and push this repo).
3. In Vercel dashboard, set Environment Variables (Project Settings > Environment):
   - JWT_SECRET (required) e.g. a long random string
   - ADMIN_USER (optional, default 'admin')
   - ADMIN_PASS (optional, default 'adminpass')
4. Deploy — Vercel will host the static frontend and serverless API endpoints.

Important notes and limitations:
- This package uses simple JSON-stored redeem codes (codes.json). For production, replace this with a proper database.
- Redeem codes in codes.json are not single-use (serverless functions cannot persist file changes across invocations reliably). For single-use, use a DB (Postgres, Supabase) or external storage.
- The download endpoint validates JWT tokens issued by /api/redeem and serves the protected file included in /protected/.
- Do NOT use this for distributing game cheats or any illegal/ToS-violating software. This project is intended for legal training assets: overlays, configs that do not automate or modify game clients.

Files of interest:
- public/index.html       -> Frontend (home + UI)
- public/redeem.html      -> Redeem and subscription UI
- public/admin.html       -> Admin panel (basic)
- protected/sample-crosshair.png -> Example asset for download
- api/redeem.js           -> Redeem API (issues JWT)
- api/download.js         -> Download API (verifies JWT)
- api/admin.js            -> Admin endpoints (list codes, add codes) - basic auth required
- codes.json              -> Preloaded redeem codes (replace as needed)
