# AGENTS.md — wskazówki dla agentów AI (nowych sesji)

Praca nad tym projektem wymaga przeczytania **`NOTES.md`** w katalogu głównym —
zawiera pełny kontekst projektu, zasady pracy oraz changelog. Zanim cokolwiek zmienisz:
przeczytaj `NOTES.md` (szczególnie sekcje "Working rules" i "Future requirements").

Najważniejsze zasady w skrócie:
- Projekt: strona pomysłów na ulepszenia infrastruktury Skarżyska-Kamiennej. Język treści: **polski**.
- Po każdej zmianie: zwięększ `build:` w `_config.yml` o 1, dopisz wpis do changelogu w `NOTES.md`,
  wypchnij na `master`, a następnie zweryfikuj deploy metodą opisaną w "Working rules"
  (curl + grep po `<!-- build: N -->`; marker pojawia się zwykle w ~60–90 s).
- `NOTES.md` musi pozostać w `exclude:` w `_config.yml`.
- CSS dodawaj do `assets/css/custom.css` — `theme.scss` NIE jest kompilowany na GitHub Pages.
- Mapa znaczników: dane w `_data/map_markings.yml`; plan i struktura opisane w `NOTES.md`
  (sekcja "Mapa miasta"). Dodawanie znacznika = tylko wpis w YAML, bez zmian w kodzie.