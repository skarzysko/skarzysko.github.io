# Project Notes — skarzysko.github.io

Working log for incremental improvements to this Jekyll GitHub Pages site.
This file is expanded with requirements as they come in.

## Current state (initial audit)

- **Theme**: "Affiliates" free Jekyll theme by WowThemesNet (Bootstrap-based).
  Demo content from the theme is still largely present and needs replacing/cleaning.
- **Config** (`_config.yml`): title `Affiliates`, email `wowthemesnet@gmail.com`,
  author `Sal`, fake social links, demo authors (`sal`, `john`), disqus `demowebsite`,
  Google Analytics placeholder (`ganalytics: UA-113961478-1`).
- **Layouts**: `default`, `page`, `post`, `categories`.
- **Includes**: `disqus.html`, `newsletter.html`, `pagination.html`, `postbox.html`, `sidebar.html`.
- **Pages**: `index.html` (hero + featured posts), `pages/about.md`, `pages/categories.html`,
  `pages/contact.html`, `pages/privacy-policy.md`, `404.html`.
- **Posts** (`_posts/`): mostly theme demo posts; one real-looking post
  `2024-02-29-porownanie.md` (Polish).
- **Menus**: `_data/menus.yml`.
- **Styles**: `_sass/bootstrap` (compiled to compressed), `assets/css`, `assets/js`, `assets/images`.
- **Plugins**: jekyll-paginate, sitemap, feed, seo-tag, archives.
- Repo: branch `master`, remote `origin` → https://github.com/skarzysko/skarzysko.github.io.git

## Observations / candidate cleanup items

1. Demo branding (theme name, WowThemesNet links, demo authors, fake social accounts) should be replaced with real identity data.
2. Hero section on `index.html` is demo copy ("Let me teach you how to become successful online").
3. Demo posts likely need removal or replacement.
4. Newsletter/disqus/analytics includes contain placeholder config — decide whether to keep.
5. `baseurl: "/sko.github.io"` vs repo name `skarzysko.github.io` — verify the GitHub Pages path is correct.

## Future requirements (append here)

- [ ] (none yet)

## Changelog of changes made

- Created this notes file.