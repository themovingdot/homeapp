# homeapp — home.themovingdot.app

Single-page launcher: site list on the left, the chosen site opens on the right (home view = preview grid).
Edit the `S` list at the top of the script in `index.html`: `[group, name, description, url, verified, embed]`.
`embed:1` opens the site inside the page; `embed:0` (site sends `frame-ancestors 'none'` / X-Frame-Options) shows its preview with an Open button instead.

Deploy: Cloudflare Pages (static, no build) → custom domain `home.themovingdot.app`,
then protect with a Cloudflare Access (Zero Trust) application on that hostname.

Previews: each card shows `previews/<slug>.jpg` (slug = name lowercased, non-letters → `-`), 16:10, ~640×400.
Missing file = placeholder with first letter + hostname. Note: this repo is public, so previews are visible to anyone.
