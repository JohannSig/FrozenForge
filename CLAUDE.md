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

- `frozenforge.is` is registered at ISNIC (isnic.is), which is where its nameservers are set.
- DNS is on Cloudflare's Free plan (moved from 1984 on 2026-12-28).
- Web records: four A records on the root to GitHub Pages, and `www` as a CNAME to `frozenforge.github.io`.
  Keep them "DNS only" (grey cloud): proxying can stop GitHub from renewing the HTTPS certificate.
- Don't add a wildcard (`*`) record. Others could claim subdomains on GitHub Pages.
- Incoming email: Cloudflare Email Routing forwards it to Gmail. It manages its own MX, SPF and DKIM records.
- Outgoing email: Gmail's "Send mail as" through Brevo's SMTP (free plan). The `brevo-code`, `brevo1`/`brevo2._domainkey` and `_dmarc` records belong to it. The SMTP key expires after 90 days without use.
- Leave mail records alone unless the task is about email.
- Show the user DNS changes before making them.

## Content

- Language: English.
- Products: Vocals (vocals.is), Kickstorm (kickstorm.io), Sovereign Online (sovereign.is).
  Their code lives in other repos.
- Product images are screenshots of the live sites, 16:9. Retake them when a product's look changes.
- Company details must match those on kickstorm.io/terms.html.
- Don't publish unreleased products, contact addresses or claims the user hasn't confirmed.
