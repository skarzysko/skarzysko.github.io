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

## Project purpose (established)

This site is **not** a personal blog — it's a page for **hometown infrastructure improvement ideas**.

- Articles cover various topics: proposals and concrete ideas on how to improve the city.
- **City**: Skarżysko-Kamienna. **Content language**: Polish.
- Audience: locals / city stakeholders interested in urban improvements.
- Content direction: idea articles (transport, greenery, public space, services, etc.),
  likely categorized by topic or district.
- Implications for future work:
  - Rebrand from "Affiliates" demo to a real site name/tagline reflecting the hometown mission.
  - Category/topic taxonomy in `_data/menus.yml` + posts front matter should map to improvement topics.
  - Remove/replace WowThemesNet demo content (hero, authors, posts, social links).
  - Possibly add sections like "About the project", contact, or how-to-propose-an-idea guidance.

## Future requirements (append here)

- [ ] (none yet)

## Changelog of changes made

- Created this notes file.
- 2nd task: Fixed broken CSS/layout on deployed page — root cause was `baseurl: "/sko.github.io"`
  while the site is served at the repo root (`skarzysko.github.io`, user page). All asset/link URLs
  resolved to a path that returns 404. Changed `baseurl` to `""`.