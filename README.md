# Better Spoti

**Better Spoti** to prosta aplikacja do personalizacji Spotify Desktop: zmieniasz wygląd klienta (motywy, kolory, efekty), włączasz dodatki (wtyczki) i od razu widzisz efekty — bez modyfikowania plików Spotify i bez ponownego logowania.

![Better Spoti — edytor motywów](screenshot.png)

## Pobierz i zainstaluj

### Wymagania

- Windows 10/11
- [Node.js 22+ (LTS)](https://nodejs.org) – jednorazowo
- zainstalowany klient **Spotify Desktop**
- Chrome, Edge lub Brave (do otwarcia aplikacji jako osobne okno; bez tego otworzy się zwykła przeglądarka)

### Instalacja w 4 krokach

1. Pobierz **[BetterSpoti.zip](https://github.com/jakubsarna259-bit/better-spoti-releases/raw/main/BetterSpoti.zip)**.
2. Rozpakuj archiwum.
3. Uruchom **Install.cmd** (jeśli nie masz Node.js, otworzy stronę pobierania — zainstaluj i uruchom `Install.cmd` ponownie).
4. Na pulpicie pojawi się skrót **Better Spoti** — gotowe!

Instalator kopiuje aplikację do `%LOCALAPPDATA%\BetterSpoti`, tworzy skrót na pulpicie i od razu ją uruchamia.

Przy pierwszym uruchomieniu Better Spoti automatycznie podłączy się do Twojego Spotify — jeśli klient nie był uruchomiony z potrzebną flagą, zostanie na chwilę zrestartowany (muzyka zatrzyma się na kilka sekund, logowanie zostaje).

## Co potrafi

- **Personalizacja całego Spotify w jednym miejscu** — zakładki „Motyw” (kolory, presety), „Elementy” (osobne ustawienia panelu bocznego, górnego paska, głównego widoku, paska odtwarzania, okładek, przycisków i pasków przewijania: kolor, przezroczystość, szkło, promienie) oraz „Efekty i CSS” (zaokrąglenia, czcionki, poświata, własny CSS). Wszystko z podglądem na żywo.
- **8 gotowych motywów**: Midnight, AMOLED, Nord, Catppuccin Mocha, Sunset, Neon Glass, Lavender Haze, Retro 95.
- **Zapis własnych motywów** i błyskawiczne przełączanie.
- **13 wbudowanych wtyczek** (lista niżej) + kreator własnych wtyczek CSS/JS.
- **Teledysk na całym tle** — jeśli utwór ma Canvas, leci jako tło aplikacji.
- **Własne tło** — wklej link do teledysku z YouTube (albo GIF-a / obrazu / wideo) i ustaw go jako tło całego Spotify — interfejs staje się przezroczysty, a Ty regulujesz widoczność tła.
- **Okno aplikacji** jak natywna appka (bez kart i paska adresu).
- **Automatyczne aktualizacje** — po prostu uruchom ponownie aplikację.

## Wbudowane wtyczki

| Wtyczka | Co robi |
| --- | --- |
| **Winyl** | Okładka w pasku odtwarzania kręci się jak płyta. |
| **Zegar** | Pokazuje godzinę obok informacji o utworze. |
| **Mini equalizer** | Animowany equalizer przy tytule utworu. |
| **Neonowy postęp** | Pasek postępu i głośności świeci akcentem motywu. |
| **Tęczowy akcent** | Płynnie zmienia odcień przycisku play i paska postępu. |
| **Gradient akcentu** | Delikatny gradient na pasku odtwarzania. |
| **Zwarta lista** | Zmniejsza wysokość wierszy list utworów. |
| **Czysty pasek** | Ukrywa dodatkowe przyciski po prawej stronie paska odtwarzania. |
| **Hover okładek** | Okładki unoszą się po najechaniu myszką. |
| **Winieta kinowa** | Przygasza brzegi ekranu. |
| **Ciepła noc** | Ciepła poświata zmniejszająca niebieskie światło wieczorem. |
| **Ambient cover** | Rozmyta okładka utworu zabarwia tło aplikacji. |
| **Teledysk na tle** | Teledysk (Canvas) bieżącego utworu jako pełne tło aplikacji. |
| **Korektor dźwięku** | Pełnoekranowa zakładka „EQUALIZER” z wykresem 6 pasm (przeciągane punkty), presetami (Bass Boost, Wokal, Rock…) i suwakami Bass/Głos/Tony wysokie. |

Własną wtyczkę dodasz w zakładce **Wtyczki → Nowa wtyczka** — wystarczy CSS i/lub JavaScript (API: `bs.onCleanup`, `bs.interval`, `bs.on`, `bs.log`, `bs.query`, `bs.queryAll`).

## Aktualizacje

Aplikacja sama sprawdza przy uruchomieniu, czy jest nowsza wersja. Jeśli tak — pobiera ją i instaluje automatycznie. Nic nie musisz robić: po prostu zamknij i ponownie otwórz Better Spoti ze skrótu.

Twoje ustawienia (wybrany motyw, włączone wtyczki, własne wtyczki) są zapisywane lokalnie i **aktualizacje ich nie kasują**.

## Jak to działa

Better Spoti łączy się z klientem Spotify przez lokalny port debugowania (`127.0.0.1:9222`) i wstrzykuje motyw oraz wtyczki do otwartego okna Spotify.

- Nie modyfikuje plików Spotify — po wyłączeniu aplikacji i zwykłym restarcie Spotify wszystko wraca do normy.
- Nie wysyła nigdzie Twojego loginu ani danych — wszystko działa lokalnie na Twoim komputerze.
- Serwer nasłuchuje tylko na `127.0.0.1:4310`.

## Rozwiązywanie problemów

- **Spotify się nie łączy** — kliknij kartę połączenia na dole panelu bocznego i wybierz „Uruchom ponownie z mostkiem”.
- **Brak skrótu na pulpicie** — uruchom ponownie `Install.cmd`.
- **Nie uruchamia się** — upewnij się, że masz zainstalowany Node.js 22+ (otwórz nowy terminal i wpisz `node --version`).
- **Aktualizacja się nie pobiera** — sprawdź połączenie z internetem i spróbuj ponownie za chwilę.
- **Po dużej aktualizacji Spotify jakiś efekt wygląda inaczej** — Spotify od czasu do czasu zmienia wygląd; wtyczkę można wyłączyć w zakładce Wtyczki.

## Uwagi

- Aplikacja jest projektem hobbystycznym i **nie jest powiązana ze Spotify AB**.
- Nazwa „Spotify” oraz logo należą do Spotify AB.
