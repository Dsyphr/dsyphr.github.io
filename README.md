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
| `/licenses/` | Open-source licences, including AI4Bharat IndicTrans2 |
| `/assets/style.css` | Shared styles |
| `/assets/icon.png` | App icon / favicon |

The site is served from the `main` branch root. `.nojekyll` disables Jekyll, so
files are served exactly as committed.

## Checks

CI validates HTML, CSS and internal links:

```bash
npm install
npm run lint
```

`html-validate` checks markup and accessibility rules, `stylelint` checks the
shared stylesheet, and lychee verifies internal links and fragments. Dependabot
keeps the npm checks and GitHub Actions current.

## Legal pages

The pages name Animesh Pathak in India and `dsyphr7@gmail.com` as the contact.
The **Placeholder check** workflow fails if a future edit leaves a `[[...]]`
token in an HTML file.

Keep the privacy and terms dates in sync when copy changes, and keep
`/delete-account/` aligned with the app's **Settings → Delete account** flow.

## Local preview

```bash
python3 -m http.server 8080
# then open http://localhost:8080/
```

Directory URLs such as `/privacy/` resolve to `privacy/index.html`.

## Deploy

Merge to `main`. GitHub Pages rebuilds automatically from the repository root.
