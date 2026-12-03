# Project domains

The project cards target `detkit.menzo.dev`, `threatintel.menzo.dev`, `logibar.menzo.dev`, and `numbers.menzo.dev`. On localhost, the gallery uses the matching `/projects/<name>/` pages for review. The numbers solver uses `/numbers/` in local preview.

Build all four standalone sites:

```sh
node scripts/build-project-sites.mjs
```

| Domain | Output directory |
| --- | --- |
| detkit.menzo.dev | dist-projects/detkit |
| threatintel.menzo.dev | dist-projects/threatintel (local preview only, not published) |
| logibar.menzo.dev | dist-projects/logibar |
| numbers.menzo.dev | dist-projects/numbers |

Each output includes its own HTML, CSS, fonts, images, theme toggle, shared navigation, and sitemap. Navigation links point back to the main portfolio.

## Detkit dashboard

The Detkit build includes the working dashboard at `/dashboard/` and its method page at `/dashboard/about.html`. Both include the shared navbar. The landing page links to these local routes, so the dashboard remains on the same subdomain.

The checked-in dashboard files come from `canmenzo/detkit/site` at commit `d109137ea376b9ff793dc7ca120c26ac64949e27`. They preserve the published rule data, filters, tooltips, and coverage chart. Refresh them from the project when its generated results change.

For a complete standalone preview:

```sh
python -m http.server 8788 --directory dist-projects/detkit
```

Open `http://127.0.0.1:8788/`, then follow **Open the dashboard**.

## Hosting

Each subdomain is the GitHub Pages site of its own repository, deployed by that repository's `.github/workflows/pages.yml`. The workflow checks out this repository, runs the build script, and publishes the matching output directory. Project source code is untouched.

| Domain | Repository | Workflow trigger |
| --- | --- | --- |
| detkit.menzo.dev | canmenzo/detkit | push to `main`, manual |
| threatintel.menzo.dev | canmenzo/ThreatIntelSearch (its own `docs/`) | push to `main` touching `docs/`, manual |
| logibar.menzo.dev | canmenzo/logibar | manual |
| numbers.menzo.dev | canmenzo/numbers | manual |

Changes here do not redeploy the subdomains. After editing a project page, shared CSS, fonts, or the build script, run:

```sh
for r in detkit logibar numbers; do gh workflow run pages.yml -R canmenzo/$r; done
```

Cloudflare DNS has a proxied `CNAME <name> -> canmenzo.github.io` per subdomain; each repository's Pages custom domain selects the site. Every record, apex included, is proxied and Cloudflare terminates HTTPS (SSL mode Full), because `.dev` is HSTS-preloaded and a site whose GitHub certificate is late does not load at all. Because those repositories are project sites of `canmenzo.github.io`, `menzo.dev/numbers/` and `menzo.dev/detkit/` redirect to their subdomains.

Edge TLS on the menzo.dev zone (set 2026-11-06): minimum TLS 1.2 with TLS 1.3 on, Always Use HTTPS, and HSTS (one year, includeSubDomains, preload, nosniff). Keep SSL mode on Full, not Full (strict): GitHub Pages cannot issue certificates for proxied hostnames, so its origin certificate does not match menzo.dev and strict mode would take every site down. Do not raise the minimum to TLS 1.3; older Android devices and many corporate proxies only speak 1.2. Custom cipher suites need Advanced Certificate Manager, so the zone uses Cloudflare's default list.

## Old domain

The site moved from canmenzo.com on 2026-10-19. A single redirect rule on the canmenzo.com zone sends `canmenzo.com`, `www` and every subdomain to the same host and path on menzo.dev with a 301. canmenzo.com expires 2026-11-15 and is not renewed, so the redirect stops then.

## Project images

The gallery uses eight dark product covers based on real project imagery, the approved Pargus reference, and 17 monochrome editorial illustrations. Gallery assets are 1536 × 864 WebP in `assets/projects/thumbnails/`. Product sharing images are 1200 × 630 PNG in `assets/projects/social/`.

`docs/project-thumbnail-prompts.json` records every cover, exact prompt, source reference, final asset and social export. Rebuild the gallery WebP files with `python scripts/build-project-thumbnails.py` on the Mac mini.

Logibar uses its product sharing image on its standalone page. Publish that subdomain with its existing manual Pages workflow after changes here.

threatintel.menzo.dev is the exception to the hosting above: since 2026-12-03 it is built from `canmenzo/ThreatIntelSearch/docs/` (index.html, style.css, privacy.html, its own og.png and screenshots, in the same style as explain.menzo.dev and babil.menzo.dev), and that repository's `pages.yml` publishes `docs/` on push. `projects/threatintel/` and its assets here no longer reach the live subdomain, so edit the page in that repository instead.

## blogspot.menzo.dev

`blogspot/` is the 2006 Blogger page: a password box that unlocks the old blog. Posts and photos are AES-256-GCM ciphertext (PBKDF2-SHA256, 600k iterations) inside `blogspot/index.html`; the photos are never committed in plaintext. The live page needs nothing else. To change the password, re-run the script against a private copy of the three original photos:

```sh
BLOGSPOT_PASSWORD='...' node scripts/encrypt-blogspot.mjs <folder with Image(374).jpg, Image(375).jpg, DSC00091.0.jpg>
```

It is the Pages site of `canmenzo/blogspot`, whose manual `pages.yml` publishes `blogspot/index.html` and `favicon.ico` from this repository, with custom domain `blogspot.menzo.dev` and a proxied `CNAME blogspot -> canmenzo.github.io` on menzo.dev. After changing the page, run `gh workflow run pages.yml -R canmenzo/blogspot`. Like the other project sites, `/blogspot/` on the main domain redirects to the subdomain.
