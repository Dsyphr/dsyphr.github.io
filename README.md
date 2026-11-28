# dsyphr.github.io

Static GitHub Pages site for Dsyphr: landing page, privacy policy, terms, support
and the account-deletion request page. No build step, no JavaScript, no
analytics, no third-party assets.

## Structure

| Path | Page |
|---|---|
| `/` | Landing page |
| `/privacy/` | Privacy policy |
| `/terms/` | Terms of service |
| `/support/` | Support, data requests, abuse/security reports, FAQ |
| `/delete-account/` | Account deletion instructions and web request |
| `/assets/style.css` | Shared styles |
| `/assets/icon.png` | App icon / favicon |

The site is served from the `main` branch root. `.nojekyll` disables Jekyll, so
files are served exactly as committed.

## Before publishing

The legal pages contain three placeholders: `[[LEGAL_ENTITY]]`,
`[[COUNTRY]]` and `[[CONTACT_EMAIL]]`. Fill them in and check
[`PLACEHOLDERS.md`](PLACEHOLDERS.md). The **Placeholder check** workflow fails
while any `[[...]]` token remains in an HTML file.

Also make sure the app build that is published actually has
**Settings → Delete account**, because `/privacy/` and `/delete-account/` say it
does.

## Local preview

```bash
python3 -m http.server 8080
# then open http://localhost:8080/
```

Directory URLs such as `/privacy/` resolve to `privacy/index.html`.

## Deploy

Merge to `main`. GitHub Pages rebuilds automatically from the repository root.
