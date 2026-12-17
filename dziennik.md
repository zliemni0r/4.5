# Dziennik — Zadanie 4.5 (szablon Spec Kit obok spec.md)

Porównanie szablonu `templates/spec-template.md` z GitHub Spec Kit ze specyfikacją `specs/001-notatnik/spec.md`:

1. **Historyjki użytkownika z priorytetami (`Priority: P1, P2, P3`) i opisem niezależnego testu (`Independent Test`)**
   - **Decyzja:** nie dopisywać.
   - **Powód:** Notatnik to prosty program na tydzień pracy dla jednej osoby o pięciu podstawowych funkcjach, więc dzielenie go na osobno wdrażane przyrosty MVP o priorytetach P1–P3 nie daje praktycznej korzyści, a jedynie powiększa dokument.

2. **Sekcja przypadków brzegowych (`Edge Cases`) — zachowanie przy braku pliku `notatki.md` przy pierwszym uruchomieniu**
   - **Decyzja:** dopisać (dodano kryterium `K6` w `specs/001-notatnik/spec.md`).
   - **Powód:** W `spec.md` brakowało odpowiedzi na warunek brzegowy pierwszego uruchomienia bez istniejącego pliku `notatki.md` — bez tego agent musiałby zgadywać, czy zgłosić błąd, czy wystartować z pustą listą i utworzyć plik dopiero przy pierwszym zapisie.
