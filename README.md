# homeapp — home.themovingdot.app

Single-page launcher listing every Moving Dot server (fleet, map/GIS, Traffic Twin, surveys, platform).
Edit the `S` list at the top of the script in `index.html`; `v:1` = verified hostname, `v:0` = to confirm.

Deploy: Cloudflare Pages (static, no build) → custom domain `home.themovingdot.app`,
then protect with a Cloudflare Access (Zero Trust) application on that hostname.
