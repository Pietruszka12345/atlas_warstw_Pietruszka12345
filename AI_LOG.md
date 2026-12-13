# Dziennik użycia AI

Zapisuj tu każde istotne pytanie do narzędzia AI (czat, generator kodu, asystent w edytorze). Deklaracja jest obowiązkowa, także wtedy, gdy z AI nie korzystasz: wpisz wtedy wiersz „nie korzystałem” przy danym ćwiczeniu.

Odpowiedź AI nie jest źródłem, dopóki jej nie sprawdzisz. Wpis z wynikiem **błąd** zostaw — nie kasuj go po poprawce. Takie wpisy przydają się na ćwiczeniu 6 i w muzeum błędów.

Data w postaci `RRRR-MM-DD`. W kolumnie „wynik” wpisz `OK` albo `błąd`.

| Data | Ćwiczenie | Narzędzie | Czego zapytałem (prompt) | Skrót odpowiedzi | Jak sprawdziłem | Wynik |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-01-01 | 1 | (przykład — usuń ten wiersz) | Zamień liczbę 13 na zapis dwójkowy, samymi znakami 0 i 1 | 1101 | Policzyłem ręcznie: 13 = 8 + 4 + 1, czyli 1101 | OK |


|2026-12-13|1||Kod ma być w javascript, zwracać tekst w cudzysłowiu jako string a nie liczba,  Wklej kod w miejsce return "", tak żeby funkcja nadal miała instrukcję return. Reszty pliku nie usuwaj. Polecenia masz w komenatrzach.  // POZIOM 0.
    // Zwróć tekst z samych znaków 0 i 1, bez przedrostka.
    // Przykład: naBity(13) ma zwrócić "1101". Liczba 0 ma zwrócić "0".
    function naBity(liczba) {
      return "";
    }

    // POZIOM 0.
    // Zwróć tekst z wielkich znaków 0-9 i A-F, bez przedrostka.
    // Przykład: naHex(13) ma zwrócić "D", naHex(255) ma zwrócić "FF".
    function naHex(liczba) {
      return "";
    }
  |// POZIOM 0.
// Zwróć tekst z samych znaków 0 i 1, bez przedrostka.
// Przykład: naBity(13) ma zwrócić "1101". Liczba 0 ma zwrócić "0".
function naBity(liczba) {
  return liczba.toString(2);
}

// POZIOM 0.
// Zwróć tekst z wielkich znaków 0-9 i A-F, bez przedrostka.
// Przykład: naHex(13) ma zwrócić "D", naHex(255) ma zwrócić "FF".
function naHex(liczba) {
  return liczba.toString(16).toUpperCase();
}


Wyjaśnienie:
- .toString(2) – zamienia liczbę na tekst w systemie binarnym.
- .toString(16) – zamienia liczbę na tekst w systemie szesnastkowym.
- .toUpperCase() – zamienia małe litery na wielkie.
Obie funkcje zwracają typ string, a nie number.

Przykładowe wyniki:
naBity(13);  // "1101"
naBity(0);   // "0"
naHex(13);   // "D"
naHex(255);  // "FF"
naHex(0);    // "0"


Zmieniłem wyłącznie zawartość instrukcji return. |Przeliczyłem w kalkulatorze|OK|

## Czego tu nie wpisuj

- haseł, kluczy API, tokenów, ciasteczek sesji,
- imienia i nazwiska, numeru albumu, adresu, numeru PESEL, prywatnych wiadomości,
- całych zrzutów czatu, jeśli zawierają cokolwiek z listy powyżej — wystarczy skrót.
