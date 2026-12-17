# 001 — Notatnik: zapis i przegląd notatek

## Cel
Jedna osoba zapisuje krótkie notatki i chce wracać do nich na tym samym komputerze bez instalowania programu do edycji plików.

## Dla kogo
Dla użytkownika zapisującego kilka notatek dziennie po polsku na jednym komputerze.

## Co robi
1. Pokazuje menu dodawania notatki, listy i podglądu treści.
2. Wyświetla zapisane notatki, najnowszą na górze.
3. Zapisuje notatkę do `notatki.md` w folderze programu w formacie Markdown.
4. Po ponownym uruchomieniu wczytuje notatki z `notatki.md`.
5. Wyświetla pełną treść wybranej notatki.

## Czego nie robi
- Nie wyszukuje ani nie filtruje notatek.
- Nie edytuje ani nie usuwa zapisanych notatek.
- Nie synchronizuje danych ani nie używa sieci.
- Nie ma ustawień i motywów.

## Kryteria akceptacji
- K1. Kiedy zapiszę notatkę z tytułem „Żółć”, to tytuł zostanie zapisany i odczytany bez zmian. Sprawdzenie: zapisać notatkę, otworzyć `notatki.md` i wyświetlić listę.
- K2. Kiedy zapiszę pięć notatek, to plik zawiera pięć nagłówków `##`, a pierwszy od góry jest najnowszy. Sprawdzenie: policzyć nagłówki i porównać kolejność.
- K3. Kiedy zapisuję notatkę, to poprzednia zawartość pliku nie ginie i zapis nie pozostawia niekompletnego pliku. Sprawdzenie: zapisać kilka notatek i ponownie uruchomić program.
- K4. Kiedy tytuł lub treść są puste, to aplikacja nie zapisuje wpisu i nie tworzy nowego nagłówka. Sprawdzenie: spróbować zapisać pustą notatkę i porównać zawartość pliku.
- K5. Kiedy zamknę i uruchomię program ponownie, to lista pokazuje tyle notatek, ile jest nagłówków w pliku. Sprawdzenie: policzyć oba zbiory.
- K6. Kiedy `notatki.md` nie istnieje przy uruchomieniu, to program uruchamia się z pustą listą i tworzy plik przy pierwszym zapisie. Sprawdzenie: uruchomić bez `notatki.md`, sprawdzić pustą listę, zapisać jedną notatkę i sprawdzić utworzenie pliku.

## Do ustalenia
- [DO USTALENIA] Co zrobić, gdy `notatki.md` jest jednocześnie używany przez inną aplikację i zapis nie może zostać wykonany — czy program ma od razu wyświetlić komunikat błędu, czy ponowić próbę kilka razy?
