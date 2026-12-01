# Notatnik-v2 — dokumenty przed kodem

Repozytorium zaczyna się od konstytucji i zapisanej decyzji. Nie ma tu jeszcze
kodu ani projektu utworzonego z szablonu.

## Rozsortowanie zdań

### Plik reguł

1. „Metoda nie może być dłuższa niż dwadzieścia linii.”
8. „Nie zmieniaj plików, o które nie było prośby.”
10. „Wszystkie pliki w UTF-8.” — tutaj rozumiem „pliki” jako pliki projektu;
    to konwencja pracy z repozytorium.

### Specyfikacja

3. „Kiedy tytuł notatki jest pusty, przycisk zapisu jest nieaktywny.”
7. „Notatki sortujemy od najnowszej.”
11. „Program uruchamia się w mniej niż dwie sekundy.”

### Konstytucja

2. „Program nie wymaga połączenia z internetem.”
5. „Program jest dla jednej osoby na jednym komputerze.”
6. „Komunikaty o błędach są po polsku.”
9. „Dane nigdy nie opuszczają komputera użytkownika.”

### Zapis decyzji

4. „Wybraliśmy Markdown zamiast JSON, bo plik ma być czytelny w edytorze.”
12. „Zrezygnowaliśmy z wyszukiwania w tej wersji, bo wydłużyłoby tydzień o
    drugi.”

## Dwa zdania zależne od kontekstu

- **2. Połączenie z internetem:** jeśli brak wymogu internetu ma być trwałą
  obietnicą dotyczącą całego programu, należy do konstytucji. Jeśli dotyczy
  tylko określonej funkcji lub wersji, jest wymaganiem jej specyfikacji.
- **10. UTF-8:** jeśli chodzi o konwencję zapisu plików projektu, należy do
  pliku reguł. Jeśli chodzi o gwarantowany format danych użytkownika, powinno
  być wymaganiem specyfikacji albo — gdy ma obowiązywać zawsze — konstytucji.

## Zasada z szablonu Spec Kit

Szablon pokazuje zasadę **Library-First**: każda funkcja zaczyna jako
samodzielna biblioteka. Dla małego notatnika wymuszanie osobnej biblioteki
dla każdej funkcji byłoby niepotrzebnym narzutem i komplikowałoby prosty
program zamiast mu pomagać.

Źródło: [szablon konstytucji GitHub Spec Kit](https://raw.githubusercontent.com/github/spec-kit/main/templates/constitution-template.md)
(odczytano 1 grudnia 2026).
