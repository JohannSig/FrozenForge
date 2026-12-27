# Frozen Forge website

Company site for Frozen Forge Studios ehf., served at https://frozenforge.is.
It shows that the company is real and showcases its products.

- Plain static HTML and CSS. No build step, framework or JavaScript unless a feature needs one.
- `docs/` is the published site (GitHub Pages, `main` branch, `/docs` folder). Everything in it is public.
- `docs/CNAME` sets the custom domain. Don't delete it.
- The repo is public too, so never commit secrets or private notes.
- To preview, open `docs/index.html` in a browser.
- Pushing to `main` publishes. Show the user visible changes before pushing.

## Domain

DNS and mail records (MX) for `frozenforge.is` are at 1984 (1984.hosting). Only the web records
(A/AAAA on the root, CNAME on `www`) belong to this site. Leave MX and other mail records alone
unless the task is about email.

## Content

- Language: English.
- Products: Vocals (vocals.is), Kickstorm (kickstorm.io), Sovereign Online (sovereign.is).
  Their code lives in other repos.
- Product images are screenshots of the live sites, 16:9. Retake them when a product's look changes.
- Company details must match those on kickstorm.io/terms.html.
- Don't publish unreleased products, contact addresses or claims the user hasn't confirmed.
