HX KittyHook Offset Viewer

Deploy as a Render Static Site:
- Root Directory: leave blank (or .)
- Build Command: leave blank
- Publish Directory: .

The page calls these documented KittyHook endpoints directly:
- GET https://offsets.kittyhook.vip/api/games
- GET https://offsets.kittyhook.vip/games/{game}/offsets.json

Open the site and click Load Games, select a game, then click Get Offsets.

Important:
- KittyHook documentation says endpoints support CORS, but the live service may still return a Cloudflare challenge or another network error.
- This page does not bypass Cloudflare or access controls.
- If browser access fails, inspect DevTools > Network and Console. A server-side proxy should only be used with an authorized access method.
