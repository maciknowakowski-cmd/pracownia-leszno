# Pracownia Leszno — strona portfolio

## Co jest w paczce
- `index.html` — treść strony
- `style.css` — wygląd i układ responsywny
- `script.js` — menu mobilne, filtrowanie galerii
- `logo.png` — logo pracowni z przezroczystym tłem
- `CNAME` — domena `pracownia-leszno.pl`

## Publikacja na GitHub Pages
1. Rozpakuj ZIP na komputerze.
2. Otwórz swoje repozytorium GitHub (np. `portfolio-meble`).
3. Wybierz **Add file → Upload files**.
4. Przeciągnij pliki z rozpakowanego folderu (nie sam folder nadrzędny) do repozytorium.
5. Kliknij **Commit changes**.
6. Wejdź w **Settings → Pages**.
7. Wybierz **Deploy from a branch**, branch `main`, folder `/ (root)`, następnie **Save**.
8. W polu **Custom domain** wpisz `pracownia-leszno.pl`, jeśli GitHub nie uzupełni go automatycznie.
9. Po poprawnej konfiguracji DNS włącz **Enforce HTTPS**.

## WAŻNE — przed publicznym uruchomieniem
1. Wszystkie zdjęcia w tej wersji są demonstracyjne i pochodzą z Unsplash. Zastąp je zdjęciami własnych realizacji. Wyszukaj w `index.html` adresy `images.unsplash.com` i zamień je na ścieżki np. `images/kuchnia-01.jpg`.
2. Dane kontaktowe, zakres usług, opis pracowni i obszar działania zostały uzupełnione na podstawie informacji przekazanych przez właścicielkę.
3. Przed publikacją sprawdź poprawność danych kontaktowych i linku do Instagrama.
4. Sprawdź prawa do wszystkich zdjęć i zgodę klientów na publikację wnętrz.

## Domena
Plik `CNAME` wskazuje `pracownia-leszno.pl`. W AZ.pl rekordy DNS muszą kierować domenę na GitHub Pages. Nie usuwaj rekordów MX, jeśli domena obsługuje pocztę.
