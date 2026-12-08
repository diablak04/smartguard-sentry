# Git i publiczne repo

> **Kiedy czytać:** przed każdym `git add` / commit / push / PR / issue. Kanban i Definicja Ukończenia:
> `docs/project/team.md` § Jak pracujemy.

## Gałęzie i commity
1. `git checkout main` → `git pull`
2. `git checkout -b feat/krotki-opis` (albo `fix/`, `docs/`, `chore/`; kebab-case, po angielsku)
3. commity `typ(zakres): opis po polsku`, np. `feat(events): zapis zdarzenia do SQLite`
4. przed PR wciągnij nowe zmiany: `git pull origin main`
5. `git push -u origin feat/krotki-opis` → Pull Request → przegląd drugiej osoby → merge

## Zasady
- Do `main` tylko przez PR. Ochrona `main` na GitHubie (12.2026) jest wyłączona; włącza ją właściciel repo.
- Asystent AI robi commit, push, PR i issue tylko na wyraźne polecenie użytkownika w bieżącej wiadomości
  („zakomituj”, „wypchnij”). Pytanie („zakomitować?”), „ogarnij”, zatwierdzony plan ani zgoda z wcześniejszej
  wiadomości nie są poleceniem: asystent kończy pracę na niezacommitowanych zmianach, mówi, co jest gotowe, i czeka.
- Issue i PR są publiczne: obowiązują te same zasady danych osobowych co w kodzie (`AGENTS.md` § Repo jest publiczne).

## Pull request
- Jeden PR = jedna rzecz (funkcja, poprawka, refaktor albo dokumenty), żeby recenzent wiedział, co ogląda.
- Dokumenty idą w tym samym PR co kod, którego dotyczą (stan w `docs/project/scope.md`, decyzja w `docs/project/decisions.md`).
  `README.md` zmieniasz tylko wtedy, gdy zmienia się to, co widzi użytkownik: nowe polecenie, nowe ustawienie
  albo funkcja przechodzi do „Co już działa”.
- Opis według szablonu `.github/pull_request_template.md` (GitHub wstawia go sam).
- Przegląd: druga osoba czyta zmiany w zakładce *Files changed*, uwagi zostawia komentarzem przy linii,
  na koniec *Approve*. Merge dopiero po akceptacji.

## Czujnik danych osobowych (opcjonalny, na twoim komputerze)
W `.git/info/zakazane.txt` wpisz nazwiska do blokowania (jedno w linii, bez pustych linii, końce linii LF; plik nie
trafia do repo). Przed commitem:
```
git diff --cached | grep '^+' | grep -i -F -f .git/info/zakazane.txt
```
Ma nic nie zwrócić. Bez czujnika przejrzyj `git diff --cached` wzrokiem.
