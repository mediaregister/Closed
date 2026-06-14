# mediaregister.net holding page

Static "this site has closed" page served via GitHub Pages, replacing the
former Media Register web application after its wind-down in mid-2026.

The page is intentionally plain (no branding, no JS, no external resources)
so it stays correct and cheap to host indefinitely.

## What's where

- `index.html` -- the holding page itself
- `404.html` -- identical to `index.html`, so any unknown path also renders
  the closure notice rather than a default GitHub Pages 404
- `CNAME` -- tells GitHub Pages the custom domain is `mediaregister.net`
- `README.md` -- this file

## Setup (one-off, on repo creation)

1. Create repo `github.com/mediaregister/closed` (or push this directory to
   wherever it ends up).
2. In repo Settings -> Pages, set **Source** to "Deploy from branch", branch
   `main`, folder `/ (root)`.
3. GitHub will read the `CNAME` file and start serving `mediaregister.net`
   from this repo.
4. Enable "Enforce HTTPS" once the certificate provisions (a few minutes).

## DNS (Cloudflare)

For the apex domain:

| Type | Name | Value |
|------|------|-------|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `mediaregister.github.io` |

(Source: <https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site>.)

For all the legacy per-account subdomains, the simplest path is a single
Cloudflare Page Rule:

- Match: `*mediaregister.net/*`
- Setting: Forwarding URL -> 301 -- `https://mediaregister.net/`

That way any visitor landing on, say, `thekitchen.mediaregister.net/licences/`
is redirected to the apex holding page.

## Updating the copy

Edit `index.html` (and mirror the change in `404.html`) and push to `main` --
GitHub Pages rebuilds within a minute. No build step.
