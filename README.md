# GeneWeb Explorer 0.2

Lokalna aplikacja przeglądarkowa do eksploracji plików GeneWeb `.gw`.

## Uruchomienie lokalne
Otwórz `index.html` w nowoczesnej przeglądarce i wybierz plik `.gw`.

## Publikacja przez GitHub Pages
1. Utwórz publiczne lub prywatne repozytorium `geneweb-explorer`.
2. Wypakuj archiwum i umieść `index.html` oraz ten plik README w katalogu głównym repozytorium.
3. W GitHub przejdź do Settings → Pages.
4. W sekcji Build and deployment wybierz Deploy from a branch.
5. Wybierz branch `main` i folder `/ (root)`, następnie Save.

Po publikacji aplikacja będzie dostępna pod adresem `https://TWOJ_LOGIN.github.io/geneweb-explorer/`.

## Prywatność
Plik genealogiczny jest odczytywany w pamięci przeglądarki i nie jest wysyłany do repozytorium ani na serwer aplikacji. Do repozytorium publikuj wyłącznie kod aplikacji, nigdy prywatny plik `.gw`.

## Ograniczenia prototypu 0.2
Parser obsługuje główne bloki `fam`, `pevt` i `notes`, podstawowe znaczniki zdarzeń oraz część znaczników źródeł. Dopasowanie osób jest konserwatywne i oparte na zgodności znormalizowanej nazwy. Wyniki należy weryfikować z oryginalną bazą i dokumentami.
