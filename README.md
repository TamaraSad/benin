# Guide 1xBet Bénin (FR)

Static landing page: a single `index.html` plus `assets/`. It needs no build step.

## Publish with GitHub Pages

Settings → Pages → Source: "Deploy from a branch" → branch `main`, folder `/ (root)`.

## Before going live

- Connexion buttons: replace the link with the login referral link from the partner dashboard (they currently use `r=registration`).
- Check against 1xbet.bj: the licence date, the payment times and minimums, and the app versions (`[X.X]`, `[XX] Mo`).
- Fill in the "Mentions légales" page and add an affiliate-link disclosure.
- The 1xBet logo in `assets/` is the operator's trademark: use the version from the affiliate programme, following its rules.

## SEO

- Each page has its own title, meta description, canonical, hreflang `fr-BJ`, Open Graph and Twitter tags.
- Structured data on each page: `WebPage`, `BreadcrumbList` and `FAQPage` (JSON-LD).
- The repo also includes `sitemap.xml`, `robots.txt`, `404.html` and a favicon.
- **When you connect your own domain**, replace `BASE` (`https://tamarasad.github.io/benin/`) everywhere: canonical tags, sitemap and robots.txt. Search engines only read `robots.txt` at the domain root, so on the GitHub subpath it does not work.
