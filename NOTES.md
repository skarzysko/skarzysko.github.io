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
- GitHub Pages deploys are usually faster than 60s — see *Working rules* for the deploy-check procedure.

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
  - Polish UI: `locale: "pl-PL"`, `lang: "pl"`, `<html lang>` from site config; template labels
    and dates translated in templates regardless of browser locale.
  - Possibly add sections like "About the project", contact, or how-to-propose-an-idea guidance.

## Working rules (append here)

- **Deploy check after push**: don't wait a fixed 60s. Instead:
  1. Wait ~10 seconds, then curl the deployed page.
  2. Compare against the previous version; if unchanged, retry after another short wait.
  3. Include a **page version marker** (e.g., commit SHA) in the check so you can detect the new deploy reliably.
  4. If the marker doesn't appear within ~2 minutes, check build status instead of blindly waiting:
     `gh api repos/skarzysko/skarzysko.github.io/pages/builds --jq '.[0]'` and
     `gh run view <id> --log-failed` — a failed build won't deploy until fixed.
- **Version marker implementation**: `_config.yml` holds `build: N` (increment on every push); `_layouts/default.html` ends with `<!-- build: {{ site.build }} -->`. After pushing, curl the deployed page and grep for `build: N`; if absent/old, wait ~10s and retry.
- Content language: Polish; site is for Skarżysko-Kamienna infrastructure improvement ideas.
- **NOTES.md must stay in `_config.yml` `exclude:`** — Jekyll renders root .md files, and
  Liquid-looking snippets in notes (e.g. `{% case %}`) break the build if not excluded.
- **Polish dates**: GitHub Pages' Jekyll (old Liquid) doesn't support locale-aware `date_to_string` ("PL"),
  nor `%-m`/`%-d` date formats, nor the `minus` filter. Use an explicit `{% case m %}` on
  `{% capture m %}{{ date | date: "%m" }}{% endcapture %}` mapping "01"–"12" → Polish month names.
  Implemented in `_includes/postbox.html` and `_layouts/post.html`; keep both copies in sync.

## Future requirements (append here)

- [ ] Rebrand: site title, hero section, nav menu ("Get this theme" link), footer credits → Skarżysko-Kamienna identity
- [ ] Remove/replace WowThemesNet demo content (hero copy, authors, social links)
- [ ] Replace demo posts with real city improvement idea articles

## Changelog of changes made

- Created this notes file.
- 2nd task: Fixed broken CSS/layout on deployed page — root cause was `baseurl: "/sko.github.io"`
  while the site is served at the repo root (`skarzysko.github.io`, user page). All asset/link URLs
  resolved to a path that returns 404. Changed `baseurl` to `""`.
- 3rd task: Full Polish localization — `lang`/`locale` set to pl, `<html lang>` dynamic,
  template labels translated (dates via `date_to_string: "other", "PL"`, pagination, postbox,
  author box, categories page, 404 page). Browser locale no longer affects theme strings.
- 4th task: Polish dates fixed for real — GH Pages Jekyll lacks PL locale & modern Liquid
  (`%-m`, `minus` filter); final approach is explicit `{% case %}` on zero-padded `%m`
  in `_includes/postbox.html` + `_layouts/post.html`. Also excluded NOTES.md from build
  (its unclosed `{% case %}` example broke the deploy of build 6). Verified live: "11 stycznia 2020".- 5th task: Polish UI menu/page titles — `Home → Strona główna`, `About → O nas`,
  `Contact → Kontakt` (top + footer menus), `Privacy Policy → Polityka prywatności`
  (footer menu + page title). Bumped `build` to 8. Left "Get this theme"/"Download"
  external theme links untouched for now.
- 6th task: Replaced the six English demo posts with Polish placeholder articles for the
  improvement scopes: Infrastruktura drogowa, Miejsca publiczne, Sport, Komunikacja
  publiczna, Dzieci, Seniorzy (files `2025-01-0*-*.md`, one category each, template body:
  problem → solution → benefits). Each is marked as placeholder to be filled later.
  Removed: tree-of-codes, red-riding, markup-example, powerful-things-markdown-editor,
  is-intelligence-enough, we-all-wait-for-summer. Kept `2024-02-29-porownanie.md`
  (real content). New posts have no `author` field — templates fall back to `site.author`.
  Bumped `build` to 9.
- 7th task: Added "Mapa miasta" section at the top of the sidebar (`_includes/sidebar.html`),
  above Newsletter — free OpenStreetMap embed iframe centered on Skarżysko-Kamienna
  (bbox ~20.85–20.92E, 51.185–51.235N; marker at the town center). Style added to
  `assets/css/custom.css` (`.sidebar-map` bleeds to section edges) — note `theme.scss`
  is NOT compiled on GH Pages (only theme.css/custom.css are linked), so custom.css is
  the right place. Bumped `build` to 10.
- 8th task: Fixed sidebar map centering — previous coords (~51.21N) pointed at Szydłowiec.
  Correct Skarżysko-Kamienna center verified via Nominatim: 51.1139, 20.8579. Updated embed
  bbox/marker in `_includes/sidebar.html`. Bumped `build` to 11.

## Mapa miasta — plan i struktura danych (do przeczytania przed zmianami w mapie)

Cel: interaktywna mapa Skarżyska-Kamiennej ze znacznikami poszczególnych propozycji
ulepszeń (remont drogi, plac zabaw, przystanek itd.), każdy znacznik linkuje do
artykułu ze szczegolami.

### Struktura danych (`_data/map_markings.yml`)

Elastyczna lista YAML — dodanie/zmiana/usunięcie znacznika NIE wymaga zmian w kodzie
szablonu. Klucze wpisu:

- `title` (wymagane): nazwa propozycji, np. "Remont ul. Wojska Polskiego"
- `icon`: emoji renderowane jako marker (🛣️ drogi, 🛝 dzieci, 🪑 przestrzenie publiczne,
  ⚽ sport, 🚌 komunikacja, 🚶 seniorzy...). dowolny emoji — bez rejestracji typów
- `category`: kategoria (spójna z kategoriami postów: Infrastruktura drogowa,
  Miejsca publiczne, Sport, Komunikacja publiczna, Dzieci, Seniorzy)
- `description`: 1–2 zdania opisujące potrzebę/proponowane ulepszenie
- `lat`, `lng` (wymagane): współrzędne WGS84; bez nich znacznik jest pomijany
- `link`: URL artykułu na stronie, np. `/infrastruktura-drogowa/`; pusty = brak linku

Znaczniki renderowane są przez `_includes/city_map.html` (Leaflet z unpkg, CDN;
ikony jako L.divIcon z emoji; popup: title + kategoria + description + link).
Mapa osadzona w sidebarze (`_includes/sidebar.html`, sekcja "Mapa miasta"), więc
pojawia się na stronie głównej i przy postach. Centrowana na rynku (51.1139, 20.8579), zoom 14.

### Jak dodać nowy znacznik

Wystarczy dopisać wpis do `markings:` w `_data/map_markings.yml` i zbudować stronę.
Zero zmian w HTML/JS/CSS. Przy przyszłych rozszerzeniach (np. filtry po kategorii,
kolorowanie ikon) zmieniamy tylko `city_map.html` + ewentualnie dodanie kluczy do YAML-a.

### Aktualny stan: 6 przykładowych znaczników dummy (jeden na kategorię), współrzędne
orientacyjne w granicach miasta — do podmiany na dokładne lokalizacje z artykułami.
- 9th task: New article "Skrzyżowanie Niepodległości, Metalowców i Legionów — potrzeba
  budowy ronda" (`_posts/2025-06-15-skrzyzowanie-niepodleglosci-metalowcow-legionow.md`,
  category Infrastruktura drogowa). Junction located via Overpass: all three streets share
  node 51.1063, 20.85193 (verified: pairwise junction intersections). Added matching map
  marker "🔄 Rondo Niepodległości / Metalowców / Legionów" in `_data/map_markings.yml`
  linking to `/skrzyzowanie-niepodleglosci-metalowcow-legionow/` (Jekyll slug = filename,
  verified locally with jekyll 3.10). Bumped `build` to 13.
