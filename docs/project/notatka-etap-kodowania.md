# Notatka zespołowa — etap kodowania

**Projekt:** SmartGuard: Sentry Edition
**Zespół:** PO `diablak04`, SM `AxmBro`, DEV `ChuckSus` · Informatyka, rok II, Inżynieria Oprogramowania
**Repozytorium:** https://github.com/diablak04/smartguard-sentry

## 1. Krótki opis wybranego fragmentu systemu

System ochrony posesji: kamera wykrywa człowieka w chronionej strefie, zapisuje zdarzenie ze zdjęciem
i wysyła alert na telefon przez Telegram, odfiltrowując fałszywe alarmy (zwierzęta, wiatr). Zdarzenia
przegląda się w panelu WWW chronionym logowaniem.

Z pełnej Karty Projektu do implementacji wybraliśmy **działający rdzeń przepływu** (nie wszystkie wymagania
karty): obraz → detekcja → potwierdzenie strefy → zapis zdarzenia → alert → panel. Wieżyczka Pan-Tilt na
ESP32 („Sentry”) jest rozszerzeniem realizowanym równolegle i nie jest wymagana do działania rdzenia
(tryb symulacji SIM, bez sprzętu i bez Dockera).

## 2. Zakres funkcjonalności

Oparty na zatwierdzonych Scenariuszach przypadków użycia (szczegółowy stan prac: [`scope.md`](scope.md)):

- **UC-01 Wykrywanie intruza** — źródło obrazu (kamera / plik MP4), detekcja YOLO (tylko ludzie, próg 0,5),
  punkt stóp w nazwanej strefie, potwierdzenie wejścia/wyjścia na 3 klatkach.
- **UC-01 (zapis)** — zapis zdjęcia JPG z ramkami + wiersz w bazie SQLite, zawsze przed wysyłką alertu.
- **UC-02 Alert** — `sendPhoto` na Telegram z podpisem (godzina, strefa); max 1 alert / 60 s na strefę;
  godziny czuwania; brak internetu nie przerywa programu.
- **UC-03 Przegląd zdarzeń** — lista od najnowszego (miniatura, data, strefa, status), duże zdjęcie
  po kliknięciu, widok czytelny na telefonie.
- **UC-04 Fałszywy alarm** — oznaczanie zdarzenia + licznik.
- **UC-07 Logowanie** — dostęp do panelu tylko po zalogowaniu (Basic Auth, dane w `.env`).
- **Rozszerzenie Sentry (PO):** wieżyczka ESP32, IFF po BLE (brelok „swój/wróg”), visual servoing — poza rdzeniem.

## 3. Wybrane technologie

| Obszar | Technologia |
|---|---|
| Język | Python 3.13 |
| Detekcja | Ultralytics YOLO (model `yolo11n`) + OpenCV |
| Panel WWW / API | FastAPI |
| Baza danych | SQLite (`sqlite3` ze standardowej biblioteki) |
| Powiadomienia | Telegram Bot API (`sendPhoto`), opcjonalnie n8n |
| CLI / tryby uruchomienia | `argparse` (standardowa biblioteka) |
| Firmware Sentry | ESP32 + Arduino C++, BLE (IFF), serwa/pompka |
| Proces i zarządzanie | GitHub + GitHub Projects (Kanban), PR z 1 approval |
| Diagramy | draw.io, DataModeler (UML, ERD) |

## 4. Uzasadnienie wyboru technologii

- **Python** — jeden język dla detekcji, logiki, bazy i API; bogaty ekosystem CV/ML, szybkie prototypowanie,
  wspólny dla całego zespołu.
- **YOLO `yolo11n` + OpenCV** — karta dopuszcza lżejszy model; pomiar dał ~40 ms/klatkę, więc działa płynnie
  na CPU bez GPU. OpenCV to standard do przechwytywania obrazu i rysowania ramek.
- **FastAPI** — lekki, nowoczesny framework; proste wpięcie Basic Auth (UC-07) i endpointów panelu,
  dobra wydajność, automatyczna dokumentacja API.
- **SQLite** — baza w jednym pliku, bez osobnego serwera; w zupełności wystarcza na skalę projektu
  i upraszcza uruchomienie na każdym komputerze.
- **Telegram Bot API** — darmowe, natychmiastowe powiadomienia ze zdjęciem bezpośrednio na telefon;
  `sendPhoto` pokrywa UC-02 bez dodatkowej infrastruktury.
- **ESP32 + BLE (Sentry)** — skan BLE robi ESP32 (ma wbudowane Bluetooth), bo komputer deweloperski go nie ma;
  RSSI mierzony przy wieżyczce lepiej oddaje odległość od celu niż dongiel w PC (zob. [`decisions.md`](decisions.md) § D-01).
- **GitHub Projects zamiast Trello** — zadania, kod i Pull Requesty w jednym miejscu; issue → PR z `Closes #`
  automatycznie domyka kartę.

---

Podział ról i właścicieli UC: [`team.md`](team.md). Decyzje techniczne i odstępstwa od karty:
[`decisions.md`](decisions.md), [`scope.md`](scope.md).
