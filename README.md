# homeapp — home.themovingdot.app

Single-page launcher listing every Moving Dot server (fleet, map/GIS, Traffic Twin, surveys, platform).
Edit the `S` list at the top of the script in `index.html`; `v:1` = verified hostname, `v:0` = to confirm.

Deploy: Cloudflare Pages (static, no build) → custom domain `home.themovingdot.app`,
then protect with a Cloudflare Access (Zero Trust) application on that hostname.

Previews: each card shows `previews/<slug>.jpg` (slug = name lowercased, non-letters → `-`), 16:10, ~640×400.
Missing file = placeholder with first letter + hostname. Note: this repo is public, so previews are visible to anyone.
