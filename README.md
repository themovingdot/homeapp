# homeapp — home.themovingdot.app

Single-page launcher listing every Moving Dot server (fleet, map/GIS, Traffic Twin, surveys, platform).
Edit the `S` list at the top of the script in `public/index.html`; `v:1` = verified hostname, `v:0` = to confirm.

Deploy: Cloudflare Workers Builds (Worker `homeapp`, static assets from `public/`, config in `wrangler.jsonc`).
Push to `main` deploys; served only on `home.themovingdot.app` behind Cloudflare Access (`workers_dev` is off).

Previews: each card shows `public/previews/<slug>.jpg` (slug = name lowercased, non-letters → `-`), 16:10, ~640×400.
Missing file = placeholder with first letter + hostname. Note: this repo is public, so previews are visible to anyone.
