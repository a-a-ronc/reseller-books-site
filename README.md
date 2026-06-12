# reseller-books-site

Public static site + remote config for the Reseller Books Chrome extension.

- `index.html` / `posts/` — landing page and SEO guides (GitHub Pages)
- `privacy.html` — the privacy policy URL used by the Chrome Web Store listing
- `config/selectors.json` — **live remote extraction config** fetched by installed
  extensions (see `docs/selector-maintenance.md` in the main repo). Bump `version`
  when editing; installed extensions pick it up within 24h or on manual refresh.

Main (private) repo: `a-a-ronc/reseller-books`.
