# 0001 — Format pliku z notatkami

**Kontekst:** W notatniku z Budowy 2 wpisy były przechowywane w jednym pliku
`notatki.txt`. Każdy zaczynał się datą i tytułem, a treść oddzielała od
następnego wpisu linia z myślnikami. Nowe notatki dopisywały się na końcu,
więc najnowsza znajdowała się na dole. Format był prosty, ale trudniej było
szybko znaleźć ostatni wpis i zachować spójny układ.

**Decyzja:** W notatniku-v2 użyjemy jednego pliku `notatki.md`. Każdy wpis
będzie miał nagłówek `##` z datą, godziną i tytułem, a treść znajdzie się
pod nim. Najnowszy wpis będzie na górze.

**Odrzucone:** Pozostawienie zwykłego pliku z separatorami — nie wyróżnia
tytułów tak czytelnie jak nagłówki Markdown. Osobny plik dla każdej notatki
— rozprasza wpisy po folderze i utrudnia przeglądanie ich razem.

**Skutki:** Plik pozostaje czytelny w zwykłym edytorze, a nagłówki ułatwiają
przeglądanie wpisów. Umieszczenie nowej notatki na górze wymaga przebudowania
zawartości pliku przy zapisie; trzeba to uwzględnić w specyfikacji i
kryteriach sprawdzających kolejność.
