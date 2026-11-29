# Website checks

The site is plain HTML and CSS served by GitHub Pages. No build step is needed.

```bash
npm install
npm run lint        # html-validate + stylelint
```

CI also checks internal links and fragments with lychee. Keep pages in
`index.html` or `/<page>/index.html`, and keep the sitemap, canonical URLs and
footer links in sync when adding a page.

Before publishing legal or product copy, run the checks and confirm the
placeholder workflow passes. Do not publish personal data, secrets or internal
contact details.
