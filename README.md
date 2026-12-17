# Keel Standard Maritime website

Simple static site. Plain HTML and CSS, no build step, no framework, no overhead.

## Run locally
Open `index.html` in a browser, or serve the folder:
`python3 -m http.server 8000`

## Publish free on GitHub Pages
1. Create a GitHub repository, for example `keel-standard-site`.
2. Push this folder to the `main` branch.
3. In repository Settings, Pages, set source to `main` branch, root folder.
4. Add custom domain `keelstandard.com` in Pages settings.
5. At GoDaddy DNS, point the domain to GitHub Pages:
   - A records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - CNAME for `www`: `<github-username>.github.io`
6. Enable Enforce HTTPS once the certificate issues.

Important: do not delete the existing Zoho Mail DNS records, MX, SPF, DKIM, when changing website records. Website and email are separate.

## Structure
- `index.html` one page site, services, rates, about, contact
- `assets/` logo marks, navy and gold

## Later
- Delivery log page with dates, boats, routes, owner quotes
- Photos section with real work photos
- Quote form, simple form service or mailto until volume justifies more
- Google Business Profile pointing here
