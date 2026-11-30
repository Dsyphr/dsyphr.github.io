# AGENTS.md — Dsyphr website

This file covers work in `Dsyphr/dsyphr.github.io`. The canonical product,
security and release policy lives in
[`Dsyphr/App/AGENTS.md`](https://github.com/Dsyphr/App/blob/main/AGENTS.md);
read it before changing legal or product copy.

Last updated: **30 November 2026**.

## What this repo is

The public Dsyphr site, served by GitHub Pages from `main`:

| Path | Page |
|---|---|
| `/` | Landing page |
| `/privacy/` | Privacy policy |
| `/terms/` | Terms of service |
| `/support/` | Support, access requests, abuse and data requests |
| `/delete-account/` | Account deletion instructions and web request |
| `/licenses/` | Open-source licences and attribution |

The site is plain HTML and CSS. There is **no build step, no JavaScript, no
analytics, no third-party assets and no cookies**. Keep it that way.

## Non-negotiable content rules

1. Dsyphr is a **closed, invite-only, 18+ beta**. Do not describe it as a public
   launch or imply that anyone can sign up.
2. Sign-in is **Google only**. No passwords, signup, SMTP or email confirmation.
3. Only accounts on the Google OAuth **Testing** list can use the app.
4. Translation is **on-device**. Both models are bundled in the APK; do not say
   they are downloaded from Hugging Face or sent to a translation service.
5. The APK is about 560 MB and needs roughly 1.1 GB free during first-run setup.
6. The download CTA must point at the **latest release**:
   `https://github.com/Dsyphr/App/releases/latest/download/Dsyphr.apk`, never a
   draft or old version.
7. Keep the full AI4Bharat IndicTrans2, AI4Bharat IndicXlit and ONNX Runtime MIT
   notices plus the wordfreq CC BY-SA 4.0 attribution on `/licenses/`. They are
   a legal requirement, not marketing copy.
8. Never promise E2EE, voice translation, Play Store availability or other future
   work as shipped.
9. Do not add tracking pixels, fonts, CDNs, analytics or embeds.
10. Do not publish real user data, conversations, email addresses or secrets.
11. Updates are delivered in the app, Wi-Fi-only by default, and are never
    silent. Do not imply that updates install without Android's confirmation.

## Copy and legal consistency

- Privacy policy, terms, support and deletion pages must match the app:
  Google-only auth, 18+ gate, bundled models, deletion cascade, blocks/reports,
  retention and processors.
- Remove a processor from the privacy table when the app stops using it.
- Update the “Effective”/“Last updated” dates when substantive copy changes.
- Account deletion must describe the app path and the web path identically.
- Grievances: acknowledge within 24 hours and aim to resolve within 15 days.
- When app behaviour changes, update all affected pages in one PR.

## Files and conventions

- `index.html` — landing page.
- `<page>/index.html` — each page; keep directory URLs for GitHub Pages.
- `assets/style.css` — shared styles. Use existing tokens/classes; do not add
  inline styles or new colours without a reason.
- `sitemap.xml` — add every public page and keep `lastmod` current.
- Footer — every page includes Privacy, Terms, Support, Delete account, Licences
  and GitHub. Keep footers in sync.
- `.htmlvalidate.json` / `.stylelintrc.json` — validator configuration.
- `package.json` — dev-only checks; no runtime dependency.

## Accessibility and HTML

- One `<h1>` per page, logical heading order and descriptive link text.
- Every image needs meaningful `alt` text, or `alt=""` when decorative.
- Icon-only controls need labels; do not rely on colour alone.
- Keep AA contrast and readable line length.
- Preserve the skip link, `lang="en"`, viewport meta and semantic landmarks.
- Use `aria-current="page"` on the active nav item.
- Avoid inline event handlers and JavaScript.

## Checks before merging

```bash
npm install
npm run lint        # html-validate + stylelint
```

CI also runs lychee for internal links and fragments. Required checks on `main`:

- `HTML and CSS`
- `Links and anchors`
- `Placeholder check`

Run `npm ci` in CI; commit `package-lock.json` when dependencies change.

## Branches, PRs and releases

- Never push directly to `main`; branch from it and open a PR.
- Conventional commits: `docs(site): ...`, `feat(site): ...`.
- Keep content changes separate from formatting churn where practical.
- Resolve review conversations; required checks must pass.
- Delete the branch after merge.
- Publishing a release does not require a site change because the download CTA
  uses the latest-release URL; update copy only when product facts change.
- Screenshots must use synthetic demo profiles, never a real account or
  conversation. Update `assets/screenshots/` together with the App demo set.
- Do not create release-specific pages or stale “what’s new” drafts.

## Documentation hygiene

Do not add scratch notes, planning docs or placeholder checklists. If a note is
durable, put it in the relevant page, `README.md` or the App policy. If a file is
obsolete, delete it and remove every reference.

When in doubt, ask rather than inventing product, legal or security claims.
