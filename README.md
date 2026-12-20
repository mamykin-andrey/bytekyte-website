# bytekyte.dev

ByteKyte's website: static files, no build step, no cookies, no analytics,
nothing loaded from other sites. A Content-Security-Policy in each page enforces
the last one, so a web font, a script or an image from elsewhere won't load.

It is the developer website and support URL for the store listings, and the home
page for Google sign-in consent screens.

- `index.html`: the apps (each with its status and links), the contact address
- `legal/index.html`: business details (art. 3:15d BW) and each app's privacy policy
- `<app>/privacy/index.html`: the privacy policies of MealTale and SMS Forwarder. The apps, their
  store listings and sign-in screens link here, so the addresses have to stay. What an app does with
  data is in its own repo (`../foodnote`, `../smsfwd`): change its page in the same piece of work.
  The old addresses forward here (`web/public/privacy.html` in foodnote, `privacy.html` in
  `../smsforwarder-website`)
- `404.html`, `style.css`, `favicon.svg`, `img/` (app icons, 144 px)

Links are root-relative (`/style.css`, `/legal/`), so the site must be served
from the domain root, which also lets `404.html` work at any path.

## When an app changes

Edit its entry in `index.html`: the status (`live`, `beta`, `testing`, `dev`),
the store link once it is published, and the privacy link. Add its privacy
policy to the list on `legal/index.html`. An app is listed once it has
something to show. Nothing else counts the apps.

## Hosting

Published on 2026-12-09 with GitHub Pages, from the public repository
`mamykin-andrey/bytekyte-website` (GitHub Free serves Pages only from public
repositories), branch `main`, root folder. A push to `main` publishes.
`CNAME` holds the domain; `_config.yml` keeps this README off the site.
HTTPS is enforced; GitHub issues and renews the certificate.

bytekyte.dev is a verified Pages domain of the `mamykin-andrey` account, so no
other account can serve a Pages site on it.

DNS is at Cloudflare. The site's records have the proxy off (DNS only), which
GitHub needs to issue the certificate:

- `A` `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
- `AAAA` `@`: 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153
- `CNAME` `www`: `mamykin-andrey.github.io` (GitHub redirects www to bytekyte.dev)
- `TXT` `_github-pages-challenge-mamykin-andrey`: GitHub's domain verification;
  keep it

The Proton mail records sit beside these; leave them as they are.

## Still to add

Art. 3:15d BW asks for two more details on the site. The lines are ready,
commented out, in `legal/index.html`:

- the VAT id (the btw-id, never the omzetbelastingnummer)
- the business address, once it is decided how it is shown

KVK should also show ByteKyte as the trade name (the rename from AtemaMobile was
sent on 2026-12-07).

## Try it locally

```bash
python3 -m http.server 4311 --bind 127.0.0.1 --directory .
```

`prototypes/` holds the design options this site was chosen from. It is
git-ignored and not part of the site.
