# Opis funkcjonalności: wykrycie intruza i alert na Telegram

Stan każdego wymagania: [`docs/project/scope.md`](../project/scope.md); kto co robi: [`docs/project/team.md`](../project/team.md).

## Wybrany fragment

- Docelowo robimy wszystkie przypadki użycia ze scenariuszy (UC-01–04 i UC-07).
- Na start, do prezentacji 12.01.2027: gdy ktoś wejdzie na posesję, właściciel dostaje jego zdjęcie na Telegramie
  (UC-01 i UC-02).
- Zaczynamy od tego, bo bez zapisanych zdarzeń panel WWW nie ma czego pokazać.

## Zakres

- Użytkownik: właściciel posesji i domownicy.
- Wejście: obraz z kamery albo nagranie MP4, strefa zaznaczona myszką (`python main.py calibrate`), dane bota
  Telegram w `.env`.
- Program szuka ludzi na obrazie.
- Gdy ktoś stoi w strefie przez 3 klatki z rzędu, program zapisuje zdjęcie i zdarzenie w bazie.
- Potem wysyła zdjęcie na Telegram z godziną i nazwą strefy.
- Wynik: zdjęcie na telefonie i wpis w bazie.

Działa poprawnie, gdy:
- jedna osoba w strefie daje jeden alert, a nie serię,
- osoba za płotem nie daje alertu,
- bez internetu program działa dalej, a zdarzenie zostaje w bazie,
- brak kamery albo nagrania daje komunikat, a nie awarię.

## Technologie

W tym fragmencie (biblioteki z `requirements.txt`):
- Python: w nim piszemy cały program (aplikacja na komputer z Windows).
- YOLO, `ultralytics` (model `yolo11n`): gotowy model, który znajduje ludzi na zdjęciu i zaznacza ich ramką;
  sam doinstalowuje PyTorch, który liczy model na procesorze.
- OpenCV, `opencv-python`: otwiera kamerę albo nagranie, rysuje ramki, zapisuje zdjęcie JPG.
- SQLite, `sqlite3`: baza danych w jednym pliku, trzymamy w niej zdarzenia; moduł wbudowany w Pythona.
- Telegram Bot API i `requests`: `requests` wysyła zapytanie do bota, a bot przekazuje zdjęcie na czat.

W kolejnych etapach: panel WWW na `fastapi` + `uvicorn` z HTML, CSS i JavaScript (`docs/project/decisions.md` § D-05);
wieżyczka na ESP32 (Arduino C++) połączona przez USB (`pyserial`).

## Dlaczego te

- Python: znamy go wszyscy i ma gotowe biblioteki do obrazu.
- YOLO: niczego nie uczymy, a klatka zajmuje ok. 40 ms, więc wystarczy zwykły laptop.
- OpenCV: kamera i nagranie działają tak samo, więc testujemy na nagraniu.
- SQLite: nie trzeba instalować serwera bazy.
- Telegram i `requests`: darmowy, zdjęcie idzie jednym zapytaniem, nie trzeba pisać aplikacji na telefon.
