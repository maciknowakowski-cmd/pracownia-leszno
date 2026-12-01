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
- [ ] **Podmień 5 zdjęć demonstracyjnych z Unsplash** na własne realizacje: wyszukaj w `index.html` `images.unsplash.com` i zamień na np. `images/kuchnia-01.jpg`. Zdjęcia zmniejsz do ok. 1600–2000 px szerokości (JPG, jakość ~80%).
- [ ] Popraw tytuły i kategorie projektów (`data-category`: `kuchnie`, `zabudowy`, `wnetrza`).
- [ ] Sprawdź zgodę klientów na publikację zdjęć wnętrz.
- [ ] Najlepiej podmień `images/projekt-kuchnia.jpg` na eksport prosto z SolidWorks (ostrzejszy niż zdjęcie ekranu).
- [ ] Po zmianach zaktualizuj datę w `sitemap.xml`.
- [ ] Po uruchomieniu dodaj stronę do Google Search Console i wizytówki Google (Profil Firmy).
