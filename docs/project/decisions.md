# Decyzje techniczne

Decyzje techniczne podjęte **w ramach** karty projektu: co wybraliśmy, dlaczego i co odrzuciliśmy.
Odstępstwa **od** karty: `docs/project/scope.md` § Odstępstwa od karty.

**Jak dopisać:** nowy numer na końcu, najnowsza decyzja na dole, nad nagłówkiem stała kotwica `<a id="d-xx"></a>`
(do linków `decisions.md#d-xx`). Starej decyzji nie kasujemy: gdy ją zmieniamy,
dopisujemy nową, a w starej ustawiamy status „zastąpiona przez D-xx”. Bez imion i nazwisk: role (PO / SM / DEV).

```
## D-xx: <co postanowiliśmy> (RRRR-MM-DD, rola)
- **Status:** przyjęta | proponowana | zastąpiona przez D-yy
- **Dotyczy:** przypadek użycia / wymaganie karty / obszar
- **Problem:** co trzeba było rozstrzygnąć
- **Decyzja:** co wybraliśmy
- **Odrzucone:** inne warianty i dlaczego nie
- **Skutki:** co to zmienia w kodzie i pracy
```

<a id="d-01"></a>
## D-01: Skan BLE dla IFF robi ESP32, nie PC (2026-11-09, PO)
- **Status:** przyjęta
- **Dotyczy:** Sentry Edition (rozszerzenie poza rdzeniem karty): rozpoznawanie swój/wróg (IFF).
- **Problem:** IFF wymaga wykrycia breloka BLE „swojego”. Komputer deweloperski nie ma Bluetooth:
  `Get-PnpDevice -Class Bluetooth` zwraca pustą listę, a `bleak` zgłasza „No Bluetooth adapter found”.
- **Decyzja:** skanuje ESP32, który ma wbudowane BLE, i wysyła do PC `IFF:<0/1>,<rssi>` po UART.
- **Odrzucone:** dongiel USB Bluetooth do PC: dodatkowy zakup, a skan i tak lepiej robić przy wieżyczce,
  bo RSSI mierzony przy niej lepiej oddaje odległość od celu.
- **Skutki** (stan na 2026-11-11): skan BLE działa w szkicu testowym `firmware/ble_test`. W głównym firmware i po stronie PC
  odczytu `IFF:` jeszcze nie ma; na razie tryb na żywo (`smartguard/live.py`) przełącza swój/wróg klawiszem `s`. `smartguard/ble_scanner.py` (`bleak`)
  zostaje tylko jako zapas dla komputera z Bluetooth. Na liście zakupów jest brelok BLE ze stałym MAC.

<a id="d-02"></a>
## D-02: Konwencja kodu i struktura folderów (2026-11-11, SM)
- **Status:** przyjęta (konwencja w PR #4, przeniesienie kodu w PR refaktoru, issue #10); układ skryptów
  w korzeniu zastąpiony przez § D-04 (jedno wejście main.py).
- **Dotyczy:** cały kod Python i konfiguracja (`config.json`); działanie programu się nie zmienia.
- **Problem:** pliki generowane (`yolo11n.pt`, `smartguard.log`) trafiały do korzenia repo albo do folderu, z którego
  ktoś uruchomił program, bo ścieżki liczyły się od bieżącego katalogu. Nazwy w kodzie były mieszane PL/EN
  (`Camera`, `Detector` obok `wczytaj_config`, `Stan`).
- **Decyzja:** nazwy w kodzie po angielsku, komentarze i teksty po polsku. Logika w pakiecie `smartguard/`,
  w korzeniu tylko skrypty do uruchomienia. Pliki generowane w `models/`, `logs/`, `data/`, ścieżki od folderu projektu.
  Szczegóły: [`docs/agents/code.md`](../agents/code.md).
- **Odrzucone:**
  - układ `src/` + `pyproject.toml`: wymaga `pip install -e .` na każdym komputerze, a pakietu nie publikujemy;
  - folder `scripts/` na skrypty: uruchomiony w nim skrypt nie widzi pakietu (sprawdzone: `python scripts/x.py` →
    `ModuleNotFoundError: No module named 'smartguard'`; ten sam skrypt w korzeniu importuje pakiet, także uruchomiony z innego folderu);
  - samo ukrycie plików w edytorze: nie naprawia ścieżek.
- **Skutki:** zmiana nazw plików, funkcji i kluczy `config.json`; każdy poprawia po niej swój `config.local.json`.
  Główne moduły z [`README.md`](../../README.md) § Jak to działa mają angielskie nazwy (`capture`, `detector`, `rules`, `events`; `notifier` i `api` powstaną pod tymi
  nazwami) i je zachowują; zmieniają się `zona`, `turret_controller`, skrypty i nazwy funkcji.

<a id="d-03"></a>
## D-03: Instrukcje dla asystentów AI i podział publiczne/prywatne (2026-11-11, SM)
- **Status:** przyjęta
- **Dotyczy:** organizacja pracy zespołu i dokumentacji (repo jest publiczne).
- **Problem:** zespół może używać różnych asystentów AI (Claude Code, Copilot, Cursor, Codex). Instrukcje były tylko
  w [`CLAUDE.md`](../../CLAUDE.md), a notatki robocze z sesji AI lądowały w publicznym `docs/`.
- **Decyzja:** wejście dla wszystkich narzędzi to [`AGENTS.md`](../../AGENTS.md) z tabelą „obszar → kod → zasady → dokumenty”; zasady
  obszarów są w `docs/agents/`, a `CLAUDE.md` tylko importuje `AGENTS.md` i `AGENTS.local.md`. Prywatne: `AGENTS.local.md`
  i `notes/` (poza gitem). To, co warte pokazania, trafia do publicznego `docs/` według [`docs/agents/docs.md`](../agents/docs.md) § Gdzie co zapisać.
- **Odrzucone:** sam `AGENTS.md` bez `CLAUDE.md`. Sprawdzone w Claude Code 2.1.322: gdy w folderze leży `CLAUDE.local.md`,
  Claude Code pomija `AGENTS.md`; import w `CLAUDE.md` wczytuje oba pliki i nie zgłasza błędu, gdy `AGENTS.local.md` nie istnieje.
- **Skutki:** kto miał `CLAUDE.local.md`, przemianowuje go na `AGENTS.local.md`. Surowy zapis sesji z 2026-11-09
  wyszedł z repo; jego trwała treść jest w § D-01, `docs/project/scope.md` (pomiar ~40 ms/klatkę) i `README.md` (uruchamianie).

<a id="d-04"></a>
## D-04: Jedno wejście `main.py` z trybami (2026-11-11, SM)
- **Status:** przyjęta
- **Dotyczy:** uruchamianie programu i układ korzenia repo; zastępuje część § D-02 (konwencja kodu) o skryptach w korzeniu.
- **Problem:** po § D-02 (konwencja kodu) w korzeniu leżały cztery skrypty (`main.py`, `demo.py`, `calibrate_zone.py`,
  `detection_preview.py`), bo skrypt uruchomiony z wnętrza pakietu nie widzi pakietu. Korzeń był przez to zatłoczony.
- **Decyzja:** w korzeniu jeden `main.py`, który argumentem wybiera tryb: `live` (domyślny, także przycisk
  Run Python File), `demo`, `calibrate`, `preview`. Logika trybów jest w pakiecie (`smartguard/live.py` itd.),
  `main.py` tylko importuje wybrany moduł i woła `run()`. Podkomendy z `argparse` (biblioteka standardowa).
- **Odrzucone:**
  - cztery skrypty w korzeniu: działa, ale korzeń rośnie z każdym nowym narzędziem;
  - `python -m smartguard.calibrate` bez skryptu w korzeniu: przycisk Run Python File nie działa bez dodatkowej
    konfiguracji VS Code, a polecenia są dłuższe.
- **Źródła:** dokumentacja Pythona `__main__` („most commonly … used to provide a command-line interface for a package”,
  pliki wejścia krótkie, logika w modułach); The Hitchhiker's Guide to Python, „Structuring Your Project” (pakiet
  w korzeniu, skrypty zarządzające typu `manage.py` w korzeniu); dokumentacja `argparse` (podkomendy, `add_subparsers()`).
  Ten sam wzorzec ma Django: `python manage.py runserver`.
- **Skutki:** nowe narzędzie = moduł w `smartguard/` z `run()` + jeden wpis w `MODES` w `main.py`.

<a id="d-05"></a>
## D-05: Panel WWW w osobnym `smartguard/api.py`, nie w `web.py` (2026-12-08, SM)
- **Status:** przyjęta
- **Dotyczy:** UC-03 (lista zdarzeń), UC-04 (fałszywy alarm), UC-07 (logowanie); wymagania [6], [8], [16], [18].
- **Problem:** `smartguard/web.py` (tryb `web`, PO) to już serwer FastAPI: podgląd z kamery i sterowanie wieżyczką.
  Trzeba było rozstrzygnąć, czy panel zdarzeń dopisać tam, czy zrobić osobno.
- **Decyzja:** osobny moduł `smartguard/api.py` (nazwa z karty § 7), uruchamiany `python main.py api`, na własnym
  porcie z `config.json`. Czyta tylko bazę SQLite i zdjęcia z `data/`, więc działa bez kamery i YOLO.
  Technologia według karty § 6.1:
  - FastAPI zwraca dane zdarzeń jako JSON i jedną stronę HTML + CSS; JavaScript (`fetch`) pobiera listę i ją rysuje,
    bez frameworków;
  - logowanie HTTP Basic Auth (`fastapi.security.HTTPBasic`), login i hasło w `.env`; bez logowania strona,
    dane i zdjęcia zwracają 401;
  - zdjęcia przez endpoint za logowaniem, nie przez `StaticFiles` (ten pominąłby logowanie).
- **Odrzucone:**
  - panel w `web.py`: działałby tylko z włączoną kamerą i wieżyczką, a SM i PO zmienialiby ten sam plik;
  - React / Vue: karta przewiduje stronę bez frameworków, a jedna lista tego nie potrzebuje.
- **Skutki:** `web.py` zostaje podglądem Sentry. Dwa serwery nie kolidują, bo mają różne porty, a każdy uruchamia się
  osobnym trybem.

<a id="d-06"></a>
## D-06: Cały system na jednym komputerze, baza w pliku SQLite (2026-12-08, SM)
- **Status:** przyjęta
- **Dotyczy:** uruchomienie systemu i to, jak moduły dzielą się bazą (UC-01–04, UC-06, UC-07).
- **Problem:** trzeba było ustalić, gdzie działają baza i panel i czy skrypt detekcji rozmawia z bazą przez HTTP.
  System ma działać na pokazie, nie trafia do użytkowników.
- **Decyzja:** wszystko działa na jednym komputerze, do którego są podpięte kamera i ESP32:
  - baza to plik SQLite w `data/`, otwierany modułem `sqlite3` z biblioteki standardowej, bez serwera bazy;
    tryb WAL (`PRAGMA journal_mode=WAL`), żeby panel mógł czytać, gdy detekcja zapisuje;
  - `python main.py live` wykrywa i zapisuje zdarzenie (`smartguard/events.py`), a potem od razu woła
    `smartguard/notifier.py`, który wysyła zdjęcie do API Telegrama i zmienia status zdarzenia na wysłane;
    nieudana wysyłka zostawia status „niewysłany”;
  - `python main.py api` (`docs/project/decisions.md` § D-05) czyta i zmienia tę samą bazę; strona odświeża listę
    przez `fetch()` co kilka sekund;
  - panel jest dostępny w sieci lokalnej (adres IP komputera i port z `config.json`); spoza niej działa tylko
    Telegram, bo to komputer sam łączy się z serwerami Telegrama;
  - podział ról: Telegram to podstawowy alert dla domownika (UC-02, rdzeń), a panel służy do przeglądu zdarzeń
    i ustawień; do panelu jest jeden login (UC-07) dla instalatora i domownika, bez podziału na role;
  - strefa i inne ustawienia z panelu (UC-06 [10], po rdzeniu): panel zapisuje je do `config.local.json` tą samą
    funkcją `save_local()`, co dziś tryb `calibrate`, a detekcja co kilka sekund wczytuje je ponownie; po
    przejściu strefy do panelu tryb `calibrate` przestaje być potrzebny, a `smartguard/zone.py` zostaje, bo
    sprawdza, czy osoba jest w strefie.
- **Odrzucone:**
  - zapis zdarzeń przez HTTP do `api.py`: dodatkowy endpoint bez zysku, gdy oba procesy są na jednym komputerze;
    ma sens dopiero wtedy, gdy detekcja przejdzie na inne urządzenie;
  - serwer w chmurze z osobną bazą (np. VPS i PostgreSQL): instalacje, przesyłanie zdjęć przez sieć i sekrety na
    obcym serwerze, a projekt nie idzie do użytkowników;
  - strefa w osobnej tabeli bazy: drugi sposób zapisu ustawień obok `config.local.json`, który już istnieje;
  - WebSocket do odświeżania listy: zdarzenia są rzadkie, odpytywanie co kilka sekund wystarcza;
  - dostęp do panelu spoza sieci lokalnej (np. tunel): wymaga instalacji, na pokazie niepotrzebny.
- **Skutki:** komputer musi być włączony, a procesy `live` i `api` uruchomione. Przeniesienie na inny komputer to
  te same procesy na nowej maszynie, bez zmian w kodzie.
