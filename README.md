# Pracownia Leszno — strona www

Statyczna strona hostowana na GitHub Pages pod adresem https://pracownia-leszno.pl

## Pliki
| Plik | Opis |
|---|---|
| `index.html` | treść strony, meta SEO, Open Graph, dane strukturalne (schema.org) |
| `style.css` | wygląd i układ responsywny |
| `script.js` | menu mobilne, filtrowanie realizacji |
| `logo.png`, `favicon-32.png`, `apple-touch-icon.png` | logo i ikony |
| `images/` | zdjęcia (projekt kuchni, obraz do udostępniania `og-image.jpg`) |
| `CNAME` | domena `pracownia-leszno.pl` |
| `robots.txt`, `sitemap.xml` | dla wyszukiwarek |

## Publikacja
1. Repozytorium → **Add file → Upload files** → przeciągnij **zawartość** folderu (razem z folderem `images`) → **Commit changes**.
2. **Settings → Pages** → *Deploy from a branch* → `main` / `/ (root)` → **Save**.
3. **Custom domain**: `pracownia-leszno.pl` (jeśli nie uzupełni się samo).
4. DNS w AZ.pl:
   - rekordy **A** dla `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - rekord **CNAME** dla `www` → `<twoj-login>.github.io`
   - nie usuwaj rekordów **MX** (poczta)
5. Po propagacji DNS zaznacz **Enforce HTTPS**.

## Do zrobienia przed startem
- [x] Zdjęcia demonstracyjne zastąpione własnymi realizacjami (folder `images/`).
- [ ] Sprawdź tytuły projektów i zgodę klientów na publikację zdjęć wnętrz.

## Sekcja „Od projektu do realizacji” (#projekty)
- Pary wizualizacja → realizacja: pliki `images/wiz-*.jpg` + `images/real-*.jpg` (800×1000 px, 4:5).
- Siatka „Wybrane projekty”: same wizualizacje 4:3 (1200×900 px), z etykietą „Wizualizacja”.

## Jak dodać nową realizację
1. Zdjęcie przytnij do proporcji 4:5 (pionowe, ok. 900×1125 px) albo ~16:10 dla dużego kafla, JPG ~80%, i wrzuć do `images/`.
2. W `index.html` skopiuj jeden blok `<article class="project-card" ...>` i podmień zdjęcie, opis `alt`, tytuł i kategorię.
3. Kategorie filtrów (`data-category`): `kuchnie`, `przedpokoje`, `salony`. Klasa `project-large` = kafel na 2 kolumny.
- [ ] Najlepiej podmień `images/projekt-kuchnia.jpg` na eksport prosto z SolidWorks (ostrzejszy niż zdjęcie ekranu).
- [ ] Po zmianach zaktualizuj datę w `sitemap.xml`.
- [ ] Po uruchomieniu dodaj stronę do Google Search Console i wizytówki Google (Profil Firmy).
