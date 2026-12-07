# bytekyte.dev

ByteKyte's website: static files, no build step, no cookies, no analytics,
nothing loaded from other sites. A Content-Security-Policy in each page enforces
the last one, so a web font, a script or an image from elsewhere won't load.

It is the developer website and support URL for the store listings, and the home
page for Google sign-in consent screens.

- `index.html`: the apps (each with its status and links), the contact address
- `legal/index.html`: business details (art. 3:15d BW) and each app's privacy policy
- `404.html`, `style.css`, `favicon.svg`, `img/` (app icons, 144 px)

Links are root-relative (`/style.css`, `/legal/`), so the site must be served
from the domain root, which also lets `404.html` work at any path.

## When an app changes

Edit its entry in `index.html`: the status (`live`, `beta`, `testing`, `dev`),
the store link once it is published, and the privacy link. Add its privacy
policy to the list on `legal/index.html`. Nothing else counts the apps.

## Hosting

GitHub Pages, from the private repository `mamykin-andrey/bytekyte-website`,
branch `main`, root folder. `CNAME` holds the domain; `_config.yml` keeps this
README off the site. DNS is at Cloudflare.

**Not published yet.** Pages is not switched on and no DNS record points
bytekyte.dev at GitHub, so the domain serves nothing (mail is unaffected).

## Before publishing

- KVK shows the trade name as ByteKyte (the rename from AtemaMobile was sent on
  2026-12-07).
- The VAT id and the business address are filled in on `legal/index.html`
  (commented-out lines are ready). How the address is shown is still to be decided.

## Publishing

1. Make the repository public: GitHub Free serves Pages only from public
   repositories, and a Pages site is public either way.
2. Repository Settings → Pages: deploy from branch `main`, folder `/ (root)`;
   custom domain `bytekyte.dev`.
3. At Cloudflare, add these with the proxy off (DNS only), so GitHub can issue
   the certificate:
   - `A` `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - `AAAA` `@`: 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153
   - `CNAME` `www`: `mamykin-andrey.github.io`
4. Once the certificate is issued (minutes to an hour), tick Enforce HTTPS, then
   check that https://bytekyte.dev and https://www.bytekyte.dev both load.

## Try it locally

```bash
python3 -m http.server 4311 --bind 127.0.0.1 --directory .
```

`prototypes/` holds the design options this site was chosen from. It is
git-ignored and not part of the site.
