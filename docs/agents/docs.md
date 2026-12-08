# Dokumenty i notatki: co, gdzie, jak pisać

> **Kiedy czytać:** zanim dopiszesz albo zmienisz coś w `AGENTS.md`, `README.md`, `docs/**`. Cel: mało plików,
> każdy potrzebny, bez powtórzeń.

## Gdzie co zapisać

Jedna rzecz = jedno miejsce; gdzie indziej tylko odnośnik.

| Co | Gdzie |
|---|---|
| Decyzja techniczna (wybór technologii, podejścia, układu) | `docs/project/decisions.md`, nowy wpis D-xx |
| Odstępstwo od karty, stan wymagania, pomiar | `docs/project/scope.md` |
| Kto robi który przypadek użycia, co moduły sobie przekazują | `docs/project/team.md` |
| Zasada pracy / kodu / sprzętu / Gita / dokumentów | `docs/agents/workflow.md` / `code.md` / `hardware.md` / `git.md` / ten plik |
| Przypadek testowy | `testy/przypadki_testowe.md` (ścieżka wymagana przez kartę pracy z GitHuba) |
| Dokumentacja na oddanie: diagramy UML, model danych, architektura, wyniki testów | `docs/design/` według `docs/README.md` § Dokumentacja na oddanie |
| Praca indywidualna z zajęć, którą trzeba było oddać przez repo | `docs/labs/` (nazwy plików jak na zajęciach) |
| Research ze źródłami i werdyktem | wiersz w `docs/research/README.md` |
| Bieżące zadanie, plan, pomysł na później | Kanban |
| Zapis sesji z AI, surowy raport, szkic | `notes/` (prywatne); to, co trwałe, przepisz krótko wyżej |

Nowy plik w `docs/agents/` tylko wtedy, gdy obszar ma więcej zasad niż kilka linii; dopisz go wtedy do tabeli
w `AGENTS.md` i do `docs/README.md`.

## Czego nie dodajemy do repo
- Surowych zapisów rozmów z AI i raportów przeklejonych 1:1: do repo idzie krótki wniosek.
- Opisu tego, co widać w kodzie, list zadań i „TODO na później” (to jest Kanban).
- Drugiej kopii tej samej wiedzy, kopii zapasowych (`*_old.py`, `v2`, `final`; od tego jest git).
- Pustych szablonów i plików „na przyszłość”: plik powstaje, gdy ma treść.
- Danych osobowych, sekretów, zdjęć i nagrań z ludźmi, dużych plików binarnych: `AGENTS.md` § Repo jest publiczne.

## Jak pisać
- Tylko to, czego nie widać w kodzie: decyzje, pułapki, sprzęt, proces. Co robić + dlaczego, jednym zdaniem.
- Zmiana faktu, nazwy albo układu = poprawka we wszystkich miejscach w tym samym commicie (Grep po starej nazwie),
  nie dopisek obok. Zmieniona decyzja: nowy wpis w `docs/project/decisions.md`, stary dostaje status „zastąpiona przez D-xx”.
- Normalnym tonem, bez wielkich liter i ozdobnych emoji; stan słowami (jest / częściowo / brak).

## Odwołania i nazwy plików
- Odwołanie = pełna ścieżka od korzenia + początek nagłówka: `docs/project/scope.md` § UC-02; do decyzji z krótką
  nazwą: `docs/project/decisions.md` § D-02 (konwencja kodu). Zmieniasz nagłówek → popraw odwołania do niego.
- Tam, gdzie czyta człowiek (`README.md`, `docs/README.md`, `docs/project/`), odwołanie można owinąć w link względny.
- Plik publiczny nie linkuje prywatnego (`AGENTS.local.md`, `notes/`), bo na GitHubie go nie ma.
- Nazwy plików: angielski kebab-case, krótki rzeczownik (`code.md`, `scope.md`); treść po polsku.
