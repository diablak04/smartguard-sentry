# SmartGuard: Sentry Edition

Ochrona posesji z kamerą: program wykrywa człowieka w wyznaczonej strefie, zapisuje zdjęcie i wysyła alert
na Telegram. Dodatek Sentry: wieżyczka na ESP32 pryska wodą w intruza, a domownika poznaje po breloku Bluetooth.

Projekt zespołowy, Inżynieria Oprogramowania, Informatyka II rok.

## Co już działa

- wykrywanie człowieka w strefie (potwierdzenie na 3 klatkach),
- wieżyczka: celowanie i strzał, z ESP32 albo w symulacji,
- podgląd i sterowanie z telefonu.

Teraz implementujemy: wykrycie intruza, zapis zdarzenia i alert na Telegram
([opis funkcjonalności](docs/design/feature-description.md)). Potem: panel WWW z logowaniem.
Stan: [`docs/project/scope.md`](docs/project/scope.md).

## Jak to działa

Program bierze obraz z kamery i szuka na nim ludzi modelem YOLO. Jeśli ktoś stoi w strefie przez 3 klatki z rzędu,
zapisuje zdarzenie ze zdjęciem w bazie SQLite, wysyła alert na Telegram i pokazuje zdarzenie w panelu WWW.
Wieżyczka celuje wtedy w intruza, ale nie w domownika z brelokiem.

## Technologie

Python 3.13, YOLO (`ultralytics`, `yolo11n`), OpenCV, SQLite, FastAPI, Telegram Bot API; ESP32 (Arduino C++).

## Uruchomienie

Windows, Python 3.13, kamera (do `demo` niepotrzebna).

```bat
py -3.13 -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

| Polecenie | Co robi |
|---|---|
| `python main.py demo` | przykładowy scenariusz bez kamery, na końcu wypisuje „Koniec scenariusza.” |
| `python main.py calibrate` | zaznaczasz strefę myszką, `z` zapisuje, `r` czyści, `q` wychodzi |
| `python main.py preview` | podgląd z kamery z ramkami wokół ludzi i zaznaczoną strefą |
| `python main.py` | system na żywo, `s` przełącza swój/wróg, `m` wycisza, `q` wychodzi |
| `python main.py web` | system na żywo z podglądem w przeglądarce telefonu pod adresem `http://<IP komputera>:8000` |

## Testy

`python main.py demo` oraz przypadki w [`testy/przypadki_testowe.md`](testy/przypadki_testowe.md).

## Ustawienia

- `config.json`: wspólne (próg YOLO, liczba klatek, zakres serw),
- `config.local.json`: twój komputer (kamera, strefa), nadpisuje wspólne; strefę zapisuje `calibrate`,
- `.env`: tokeny i hasła.

Dwa ostatnie są poza repo.

## ESP32 i wieżyczka (opcjonalnie)

Bez ESP32 program działa, polecenia wieżyczki idą do logu. Firmware: `firmware/`, podłączenie i wgrywanie:
[`docs/agents/hardware.md`](docs/agents/hardware.md).

## Zespół

| GitHub | Rola | Zakres |
|---|---|---|
| `diablak04` | Product Owner | wykrywanie, wieżyczka |
| `AxmBro` | Scrum Master | zapis zdarzeń, panel WWW |
| `ChuckSus` | Developer | alert na Telegram |

Dokumentacja: [`docs/README.md`](docs/README.md).
