# Dziennik użycia AI

Zapisuj tu każde istotne pytanie do narzędzia AI (czat, generator kodu, asystent w edytorze). Deklaracja jest obowiązkowa, także wtedy, gdy z AI nie korzystasz: wpisz wtedy wiersz „nie korzystałem” przy danym ćwiczeniu.

Odpowiedź AI nie jest źródłem, dopóki jej nie sprawdzisz. Wpis z wynikiem **błąd** zostaw — nie kasuj go po poprawce. Takie wpisy przydają się na ćwiczeniu 6 i w muzeum błędów.

Data w postaci `RRRR-MM-DD`. W kolumnie „wynik” wpisz `OK` albo `błąd`.

| Data | Ćwiczenie | Narzędzie | Czego zapytałem (prompt) | Skrót odpowiedzi | Jak sprawdziłem | Wynik |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-13 | 1 | ChatGPT | Kod ma być w JavaScript i zwracać tekst jako string, a nie liczbę. Wklej kod w miejsce `return ""`, tak żeby funkcja nadal miała instrukcję return. Reszty pliku nie usuwaj. Funkcja naBity ma zwracać liczbę w systemie binarnym bez przedrostka, np. 13 jako "1101", a 0 jako "0". Funkcja naHex ma zwracać liczbę w systemie szesnastkowym wielkimi literami, np. 13 jako "D", a 255 jako "FF". | `function naBity(liczba) { return liczba.toString(2); }` <br><br> `function naHex(liczba) { return liczba.toString(16).toUpperCase(); }` <br><br> Metoda toString(2) zamienia liczbę na tekst w systemie binarnym, toString(16) w systemie szesnastkowym, a toUpperCase() zamienia małe litery na wielkie. Obie funkcje zwracają typ string. | Przeliczyłem w kalkulatorze. | OK |
| 2026-12-13 | 1 | ChatGPT | „jak zrobic ten konwerter zeby nie zmieniac nic w pliku, ale zeby przeliczal w druga strone” oraz „wklej to do tego” (załączony kod HTML). | Dodano osobny formularz do konwersji BIN i HEX na system dziesiętny oraz funkcje `zBitow(liczba)` z `return parseInt(liczba, 2).toString();` i `zHex(liczba)` z `return parseInt(liczba, 16).toString();`. Dodano sprawdzanie poprawności znaków i zakresu liczb. Zachowano pierwotne funkcje i testy. |Sprawdziłem ręcznie w kalkulatorze | OK |
| 2026-12-13 | 2 | ChatGPT | Uzupełnij schemat blokowy wyszukiwania liniowego, opisz działanie wyszukiwania liniowego i binarnego, oblicz liczbę kroków oraz znajdź błąd w funkcji `szukajBinarnieOdAI` na podstawie załączonego kodu HTML. | Przygotowano opis obu algorytmów oraz tabelę pomiarów. Dla liczby 47 wyszukiwanie liniowe wykonuje 16 kroków, a binarne 5. Dla liczby 3 wyszukiwanie liniowe wykonuje 16 kroków, a binarne 4. Wykryto błąd w pierwotnej funkcji AI polegający na ustawieniu `lewy = srodek;` zamiast `lewy = srodek + 1;`. Błąd powodował wielokrotne sprawdzanie tego samego elementu i osiągnięcie limitu 32 kroków. | Przeanalizowano działanie algorytmów oraz zmiany granic wyszukiwania dla przykładowych liczb 2, 23, 47, 3 i 100. | błąd |


## Czego tu nie wpisuj

- haseł, kluczy API, tokenów, ciasteczek sesji,
- imienia i nazwiska, numeru albumu, adresu, numeru PESEL, prywatnych wiadomości,
- całych zrzutów czatu, jeśli zawierają cokolwiek z listy powyżej — wystarczy skrót.
