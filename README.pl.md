# ⚡ Inazuma Eleven TCG

**Kolekcjonerska gra piłkarska na Discordzie, z taktycznymi meczami rozgrywanymi na żywo w przeglądarce.**

Gracze zbierają karty, budują składy, handlują na rynku sterowanym przez graczy, a potem grają ze sobą w turowym silniku meczowym - podania, drybling, hissatsu, rzuty karne - po połączeniu WebSocket. Wszystko wokół meczu (ekonomia, paczki, rynek, ranking, turnieje, kampania) obsługują komendy slash na Discordzie.

🇬🇧 [English version of this document →](README.md)

<p align="left">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/discord.py-2.5-5865F2?logo=discord&logoColor=white" alt="discord.py">
  <img src="https://img.shields.io/badge/FastAPI-WebSockets-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/PostgreSQL-Tortoise%20ORM-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/testy-386%20zielonych-success" alt="Testy">
  <img src="https://img.shields.io/badge/kod-~43k%20linii-informational" alt="Rozmiar">
</p>

---

## Spis treści

- [Czym jest ten projekt](#czym-jest-ten-projekt)
- [Zrzuty ekranu](#zrzuty-ekranu)
- [Funkcje](#funkcje)
- [Architektura](#architektura)
- [Decyzje inżynierskie](#decyzje-inżynierskie)
- [Testy](#testy)
- [Stos technologiczny](#stos-technologiczny)
- [Skala projektu](#skala-projektu)
- [Uruchomienie](#uruchomienie)

---

## Czym jest ten projekt

Działająca, wieloosobowa gra na serwerze Discord, budowana i utrzymywana samodzielnie przez kilka miesięcy. Celowo składa się z dwóch produktów, które dzielą jeden zbiór reguł:

1. **Bot Discord** - 27 modułów komend obejmujących całą metagrę: zdobywanie waluty, otwieranie paczek, budowanie składu, handel kartami, wspinanie się po drabince ELO, prowadzenie wielofazowych turniejów, rozwijanie własnego zawodnika.
2. **Serwer meczowy** - aplikacja FastAPI + WebSocket serwująca jednoplikowy klient JavaScript. Dwóch graczy otwiera link, widzi to samo boisko i rozgrywa turowy mecz taktyczny: 11 na 11, ruch pozycyjny, przewagi żywiołów, wytrzymałość, punkty techniczne, hissatsu, łańcuchy strzałów, pojedynki z bramkarzem, faule i rzuty karne.

Z inżynierskiego punktu widzenia ciekawa jest nie liczba funkcji, tylko to, że gra o tylu przenikających się systemach pozostaje testowalna. Reguły mieszkają w jednym miejscu, przeciwnik komputerowy używa **tych samych** funkcji rozstrzygających co kliknięcie człowieka, a zmiany balansu są przyjmowane albo odrzucane na podstawie pomiaru, nie przeczucia.

---

## Zrzuty ekranu

> _Podmień poniższe miejsca na własne zrzuty._

| Mecz w przeglądarce | Kreator składu |
|---|---|
| ![Mecz](docs/screenshot-match.png) | ![Skład](docs/screenshot-team.png) |

| Otwieranie paczek | Drabinka turniejowa |
|---|---|
| ![Paczki](docs/screenshot-packs.png) | ![Turniej](docs/screenshot-tournament.png) |

---

## Funkcje

### ⚽ Silnik meczowy

Serce projektu. Turowy, taktyczny mecz piłkarski rozgrywany przez dwóch ludzi (albo człowieka i komputer) we wspólnym widoku w przeglądarce.

- **Pozycyjne boisko 11 na 11** - każdy zawodnik ma współrzędne aktualizowane co turę wedle slotu formacji i wytycznej taktycznej (wychodź wysoko, trzymaj linię, kryj piłkę, wchodź do środka, odwrotna noga…). Wytyczne siedzą w `roles.json`, nie w kodzie.
- **Opcje ofensywne** - podanie krótkie, prostopadłe, przerzut, drybling, strzał oraz łańcuchowe strzały kombinowane.
- **Reakcje obronne** - przechwyt, odbiór, blok, obrona bramkarza - każda rozstrzygana pojedynkiem, w którym broniący dostaje realne okno decyzji.
- **Systemy zasobów nałożone na to wszystko** - spadek wytrzymałości, punkty techniczne wydawane na hissatsu, drużynowy Rozpęd, Energia i Przebudzenia (czasowe mnożniki statystyk z „jokerem" rozstrzygającym pojedynek).
- **Żywioły w układzie kamień-papier-nożyce** - Ogień › Las › Wiatr › Góra › Ogień, wpływające na siłę pojedynku.
- **Zgranie i pasywki** - synergia składu z klubów/narodowości/żywiołów, losowane pasywki kart, pasywki trenerów, bonusy formacji.
- **Faule, karne, przerwa, zmiany, walkowery, powtórki.**
- **Mecz przeżywa restart serwera** - pełny stan jest serializowany na dysk i odtwarzany.

### 🎮 Tryby rozgrywki

| Tryb | Opis |
|---|---|
| **Mecz rankingowy** | Gracz kontra gracz, z ELO, nagrodami i ochroną przed nabijaniem punktów |
| **Mecz z botem** | Gra przeciwko komputerowi, z wyborem klubu rywala i mnożnika siły |
| **Battles** | Mapa wyzwań z komputerem: progresja odblokowań, wymagania składowe, nagrody za poziom |
| **Rzuty karne** | Osobny tryb z własną stroną, regułami i dziennym limitem nagród |
| **Turnieje** | Wielofazowe wydarzenia: kwalifikacje → grupy → drabinka pucharowa, z publiczną stroną drabinki |

### 🃏 Kolekcja i ekonomia

- **309 kart zawodników** i **14 trenerów**, z poziomami rzadkości, szablonami eventowymi i grafiką generowaną po stronie serwera przez Pillow.
- **9 typów paczek** z ważoną zawartością, tygodniowymi limitami otwierania i ekwipunkiem nieotwartych paczek.
- **99 hissatsu**, **43 pasywki**, **45 przedmiotów** jako osobne zbieralne.
- **Rynek sterowany przez graczy** - wystawianie duplikatów, kupowanie od innych, historia cen dla każdej karty.
- **Poczekalnia duplikatów** - przelosowywanie pasywek na duplikatach albo masowa sprzedaż.
- **SBC (Wyzwania Budowania Składu)** - oddaj skład spełniający zestaw warunków w zamian za nagrodę; warianty jednorazowe i odnawialne.
- Zadania dzienne, kalendarz logowania, osiągnięcia, kody promocyjne, minigry, koordynatorki (czasowe wzmocnienia).

### ⭐ MyStars - własny zawodnik

Stwórz własnego piłkarza, rozwijaj go doświadczeniem zdobytym w meczach, rozdaj punkty umiejętności na pięć statystyk, wybierz żywioł, przebudzenie, perk i załóż techniki. Postać jest konwertowana w locie na zwykłą kartę, więc gra dokładnie według tych samych reguł co każda inna.

### 🌍 Lokalizacja

Pełne wsparcie polskiego i angielskiego. Utrzymuje to w ryzach twarda reguła projektu: **warstwa logiki nigdy nie zwraca tekstu.** `core/`, `ai/`, `match_engine/` i `movement.py` zwracają dane strukturalne; dopiero warstwa Discorda zamienia je na przetłumaczony napis.

---

## Architektura

```mermaid
flowchart TB
    subgraph discord["Warstwa Discord - tylko prezentacja"]
        cogs["27 cogów<br/>komendy slash, embedy, widoki"]
    end

    subgraph logic["Warstwa logiki - czysta, bez Discorda i I/O"]
        core["core/<br/>ekonomia · analiza rynku · limity paczek<br/>reguły składu · turnieje · battles · zadania"]
    end

    subgraph engine["Silnik meczowy - jeden zbiór reguł"]
        me["match_engine.py<br/>pojedynki, podania, strzały, zasoby"]
        mv["movement.py<br/>pozycjonowanie, wytyczne taktyczne"]
        ai["ai/bot.py<br/>przeciwnik komputerowy - tylko wejścia"]
    end

    subgraph server["Serwer meczowy"]
        fastapi["FastAPI + WebSocket<br/>match_server.py"]
        client["Jednoplikowy klient JS<br/>match_page.html"]
        store["match_store<br/>stan odporny na restart"]
    end

    db[("PostgreSQL<br/>Tortoise ORM")]
    json[("Dane gry w JSON<br/>karty · hissatsu · pasywki<br/>formacje · wytyczne · paczki")]

    cogs --> core
    cogs --> db
    cogs -->|"REST: utwórz mecz"| fastapi
    core --> db
    fastapi --> me
    me <--> mv
    ai --> me
    ai --> mv
    fastapi <-->|"WebSocket: rozgłaszanie stanu"| client
    fastapi --> store
    me --> json
    core --> json
```

### Reguła warstw

| Warstwa | Wolno jej | **Nie** wolno jej |
|---|---|---|
| `cogs/` | Wejście/wyjście Discorda, embedy, widoki, lokalizacja | Liczyć wyniki gry |
| `core/`, `ai/`, `match_engine/`, `movement.py` | Reguły, matematyka, decyzje | Wiedzieć o Discordzie, produkować tekst dla gracza |
| `match_server.py` | Transport, sesja, orkiestracja | Trzymać drugą kopię reguł |

To właśnie dzięki temu projekt w ogóle da się testować: 386 testów uruchamia warstwę logiki bez bota, bez bazy i bez sieci.

---

## Decyzje inżynierskie

To są rzeczy, o których faktycznie chciałbym porozmawiać na rozmowie technicznej.

### 1. Przeciwnik komputerowy nie ma własnych reguł

`ai/bot.py` produkuje **wyłącznie wejścia** - do kogo podać, w którą stronę kiwać, na którą technikę wydać TP. Nigdy nie liczy wyników. Czy podanie doszło, czy strzał wpadł, ile terenu daje wygrany drybling - to zostaje w `match_engine.py`, a bot woła dokładnie te same funkcje, które wywołuje kliknięcie człowieka.

Także *ocena sytuacji* korzysta z predykatów silnika (`is_offside`, `intercept_reach`, `can_player_shoot`, `get_pass_candidates`) zamiast z własnych przybliżeń. Zysk: poprawka wzoru przechwytu działa dla człowieka i dla bota tego samego dnia, a bot nie ma jak zacząć grać według nieaktualnego przepisu.

Poziomy trudności to **wagi, a nie osobne boty** - ta sama ścieżka decyzji z inną szansą na świadomy wybór gorszego wariantu. Trzy kopie kodu „łatwy / średni / trudny" rozjechałyby się po pierwszej zmianie mechaniki.

### 2. Balans jest mierzony, nie deklarowany

Każda nietrywialna zmiana w AI przeszła przez stanowisko head-to-head: 100–200 meczów na wariant, identyczne składy, zamieniane strony, z progiem szumu (2σ) policzonym **przed** odczytaniem wyniku.

To wielokrotnie zabiło zmiany, które *wyglądały* na oczywiście słuszne. Przykład prosto z notatek balansowych: nadanie botowi drużynowego szyku taktycznego w neutralnym stanie 0:0 dało **+29 na jednym składzie, +15 na drugim i −41 na trzecim** - ta sama formacja we wszystkich trzech, czyli „poprawa" była dopasowaniem do jednego zestawu kart, mieszczącym się w rozrzucie ±40. Odrzucone; stan neutralny został przy zwykłym „balance".

Przypadek odwrotny: przebudowa oceny podania (cztery osobne błędy modelu, w tym ryzyko sumowane po *wszystkich* obrońcach, choć silnik wystawia zawsze dokładnie jednego) dała **+30, +34, +19 i +28 na czterech różnych składach** - dostatecznie spójnie, żeby zostawić.

Pomiar wyłapał też emergentny exploit. Po naprawie bot odkrył, że przerzut jest nieproporcjonalnie mocny - nie przez liczby, tylko dlatego, że przerzut rozstrzyga się natychmiast i *całkowicie pomija fazę reakcji broniącego*. Bot znalazł jedyną akcję, która wyłącza przeciwnika z gry. Zamiast po cichu ściąć liczbę, kara została dostrojona pod zmierzone użycie (45 → przerzut w 24,7% podań, wszystkie trzy typy dalej widoczne, bot dalej mierzalnie mocniejszy) i udokumentowana razem z warunkiem, po spełnieniu którego należy ją zdjąć.

### 3. Dane, nie kod

To, co się stroi, mieszka w JSON-ach - wytyczne taktyczne (`roles.json`), mnożniki przebudzeń (`summon.json`), formacje, zawartość i wagi paczek, definicje kampanii (`battles.json`), wymagania SBC. Zaczęło się od błędu: mnożniki przebudzeń istniały *jednocześnie* jako drabinka if/elif w silniku i w `summon.json`, i po cichu się rozjechały - bot pokazywał graczowi ×1,5, a mecz liczył ×1,25.

Każdy loader trzyma ten sam kontrakt: brak pliku albo uszkodzony JSON **nigdy nie wywraca silnika**. Wchodzą wartości awaryjne, identyczne z wcześniej zaszytymi, a błędne wpisy są odrzucane głośno przy wczytywaniu (nieznana nazwa statystyki, mnożnik niebędący liczbą) zamiast cicho nie działać w trakcie meczu.

### 4. Ochrona przed nadużyciami jako pełnoprawny system

Żywa gra z ekonomią przyciąga oczywiste nadużycia, więc każde ma dedykowany, przetestowany moduł:

- **Nabijanie ELO** - każdy mecz rankingowy zapisuje się pod *posortowanym kluczem pary graczy*, więc naprzemienne A–B, A–C, A–B nie resetuje licznika, jak stałoby się przy naiwnym sprawdzeniu „ten sam przeciwnik dwa razy pod rząd". Powtarzane pary i bierni przegrywający dostają obcięte nagrody, a powód jest zapisany przy wpisie do wglądu.
- **Zmowa na rynku** - `core/market_watch.py` wyciąga wnioski z czasu sprzedaży i pozycji ceny wewnątrz widełek danej karty: coś wystawionego przy podłodze i kupionego w pięć minut znaczy, że ktoś czekał z palcem na przycisku. Moduł oznacza też pary handlujące wyłącznie w jedną stronę.
- **Wykrywanie makr** - captcha odpalana z licznika komend, z eskalującymi ostrzeżeniami i czasową blokadą.
- **Porzucanie meczów** - trzy nieodegrane tury to walkower; recydywiści w oknie 24 h dostają dodatkową karę ELO ponad zwykłą przegraną, bo pierwsze rozłączenie bywa pechem, a trzecie jest nawykiem.
- **Limity** - tygodniowe limity paczek i dzienne limity nagród resetowane po dacie w jednej strefie czasowej, więc bot wyłączony przez całą niedzielę i tak zresetuje je poprawnie.

### 5. Uwierzytelnianie: od „coś, co masz" do „kim jesteś"

Link do meczu niósł początkowo token. Token to *coś, co się ma* - a rzecz, którą się ma, można komuś oddać. Wklejenie URL-a koledze pozwalało mu grać za właściciela konta, a serwer nie miał jak odróżnić jednego od drugiego.

Rozwiązaniem jest Discord OAuth2 o **najwęższym możliwym zakresie** (`identify` - ID, nazwa, avatar; bez maila, bez dostępu do konta, bez potrzeby weryfikacji aplikacji). Tożsamość potwierdza Discord, a dowodem jest podpisane HMAC ciasteczko, które zostaje w przeglądarce i **nie podróżuje razem z linkiem**.

Degraduje się łagodnie: bez kompletu zmiennych środowiskowych `enabled()` zwraca `False` i serwer działa dokładnie jak wcześniej. Wdrożenie kodu i konfiguracja aplikacji OAuth nie muszą wydarzyć się w tej samej minucie, a praca lokalna nie wymaga certyfikatu HTTPS.

### 6. Turnieje: mierzenie własnej obecności, nie cudzej nieobecności

Wielofazowe turnieje (kwalifikacje → grupy → drabinka) muszą same domykać rundy, gdy gracze się nie stawiają. Naiwne podejście - liczenie nieodebranych zaproszeń - jest do wykorzystania: wyślij dziesięć zaproszeń i wyjdź, a „nieobecność" przeciwnika zostaje w papierach.

System odwraca więc pomiar. Gracze zgłaszają **okna dostępności** („jestem przy komputerze przez najbliższą godzinę"). Zgłoszenie dziesięciu okien pod rząd nadal opisuje jednego obecnego gracza i nikomu nie szkodzi. Kto przez całą rundę nie zgłosił nic, przegrywa walkowerem; kto zgłaszał, ale nie trafił na przeciwnika, nie traci nic.

Składy są też **zamrażane przy zapisach** i można je zgłosić na nowo dopiero na starcie kolejnej fazy - inaczej gracz podmienia drużynę między rundami i turniej przestaje cokolwiek mierzyć.

### 7. Pragmatyczne decyzje schematu bazy

`generate_schemas()` z Tortoise zakłada *brakujące tabele*, ale nie dokłada kolumn do istniejących. Na działającej bazie dodanie pola do modelu `User` wywraca każdą komendę dotykającą profilu, dopóki ktoś ręcznie nie zrobi `ALTER TABLE`.

Dlatego nowe liczniki per-gracz, które pojawiły się po starcie (cooldowny SBC, dzienne konkursy karnych), mieszkają we własnych małych tabelach. Tam, gdzie kolumna JSON *jest* właściwym wyborem - garść liczb czytanych zawsze w całości i tylko dla jednego gracza, jak postęp w kampanii - jest to decyzja świadoma i udokumentowana przy samym polu.

Podobnie opcjonalny moduł jest odcięty flagą funkcji *na poziomie modelu*: bezwarunkowe zadeklarowanie kolumn oznaczało, że Tortoise wstawiał je do każdego `SELECT`-a po użytkowniku, więc baza bez nich wywracała każdą komendę profilową - dla ozdobnika, który nie był nawet używany.

### 8. Mecze odporne na restart

Mecz rozciąga się na wiele żądań HTTP i potrafi trwać długo. `match_store` serializuje pełny stan silnika na dysk, więc restart serwera w połowie gry jej nie niszczy. To ograniczenie widać też wewnątrz silnika: bufory wstrzymujące informacje przed broniącym graczem (patrz niżej) są polami dataclassy, a nie stanem lokalnym, właśnie dlatego, że tylko pola dataclassy przeżywają serializację.

### 9. Zatykanie wycieków informacji w interfejsie

Subtelna rzecz, warta wymienienia: panel debug pokazywał siłę strzału i krytyka **w momencie oddania strzału** - czyli zanim broniący zdecydował, czy wydać TP na obronę. Broniący mógł odczytać liczby przesądzające o wyniku i podjąć decyzję z pełną wiedzą.

Naprawa buforuje te linie logu od chwili rozpoczęcia strzału i wypuszcza je dopiero po pełnym rozstrzygnięciu akcji (obrona, blok albo koniec fazy) - przez wszystkie trzy granice żądań, na które potrafi rozciągnąć się jeden strzał.

---

## Testy

**386 testów w 16 zestawach**, wszystkie uruchamialne bez tokena Discorda, bez bazy i bez sieci.

| Zestaw | Zakres |
|---|---|
| `test_match_engine.py` | Pojedynki, podania, strzały, zasoby, przebudzenia, faule |
| `test_bot.py` / `test_bot_serwer.py` | Decyzje AI oraz tempo tur bota po stronie serwera |
| `test_duel_golden.py` / `test_positioning_golden.py` | Wzorcowe migawki regresyjne wyjścia pojedynków i pozycjonowania |
| `test_battles.py` | Odblokowania kampanii, wymagania składowe, nagrody |
| `test_tournament.py` / `test_tournament_service.py` | Algorytmy kojarzenia par, przejścia faz, walkowery |
| `test_ranked_limits.py` | Reguły przeciw nabijaniu ELO |
| `test_market_watch.py` | Analiza cen i sygnały zmowy |
| `test_match_auth.py` | Przepływ OAuth, podpisywanie ciasteczek, próby manipulacji |
| `test_pack_limits.py`, `test_penalties.py`, `test_squad_rules.py`, `test_sell_originals.py`, `test_penalty_locales.py` | Limity, reguły i kompletność tłumaczeń |

Dwie decyzje testowe warte odnotowania:

- **Pliki wzorcowe.** `golden_duels.json` i `golden_positions.json` przypinają wyjście silnika dla ustalonego zestawu wejść. Przypadkowa zmiana wzoru pokazuje się jako różnica w pliku, a nie jako zgłoszenie gracza trzy tygodnie później.
- **Testy regresyjne są weryfikowane przez ich złamanie.** Po wprowadzeniu poprawki stary kod jest wstrzykiwany z powrotem, żeby potwierdzić, że nowy test faktycznie przy nim czerwieni. Test regresyjny, który przechodzi i przed poprawką, i po niej, nie testuje niczego.

---

## Stos technologiczny

| Obszar | Technologia |
|---|---|
| Bot | Python 3.10+, `discord.py` 2.5 (komendy slash, cogi, widoki, modale) |
| Serwer meczowy | FastAPI, Uvicorn, natywne WebSockety |
| Baza danych | PostgreSQL przez Tortoise ORM (async) |
| Uwierzytelnianie | Discord OAuth2 (`identify`), ciasteczka sesji podpisane HMAC |
| Frontend | Jednoplikowy klient vanilla JS + CSS (~6 tys. linii), bez frameworka, bez kroku budowania |
| Generowanie grafik | Pillow - karty, karty rangi, mapy kampanii, otwieranie paczek |
| Dane gry | JSON, wczytywane na gorąco, walidowane przy starcie |
| Wdrożenie | VPS z Linuksem, nginx + certbot (HTTPS), bot i serwer meczowy na jednej maszynie |

---

## Skala projektu

| | |
|---|---|
| Python | ~43 300 linii |
| Frontend (HTML/CSS/JS) | ~7 600 linii |
| Testy | 386, w 16 zestawach (~7 200 linii) |
| Moduły komend Discorda | 27 |
| Moduły logiki (`core/`) | 23 |
| Karty zawodników | 309 |
| Hissatsu / pasywki / przedmioty | 99 / 43 / 45 |
| Formacje / trenerzy / typy paczek | 8 / 14 / 9 |
| Języki | polski, angielski |

---

## Uruchomienie

Repozytorium nie zawiera sekretów. Konfiguracja jest w całości środowiskowa:

```
BOT_TOKEN               Token bota z Discord Developer Portal
DB_URL                  Connection string do PostgreSQL
MATCH_SERVER_URL        Wewnętrzny adres serwera meczowego (na produkcji pętla zwrotna)
MATCH_PUBLIC_URL        Publiczny adres HTTPS, który gracze widzą w linkach do meczu
DISCORD_CLIENT_ID       ID aplikacji OAuth     (opcjonalne - bez tego OAuth sam się wyłącza)
DISCORD_CLIENT_SECRET   Sekret aplikacji OAuth (opcjonalne)
MATCH_SESSION_SECRET    Klucz podpisujący ciasteczka sesji
```

Dwa procesy:

```bash
uvicorn match_server:app --port 8000
```

```bash
python main.py
```

Praca lokalna korzysta z `.env.local`, który nadpisuje `.env` i jest w `.gitignore` - dzięki temu uruchomienie bota z IDE, z konsoli i ze skryptu pomocniczego zachowuje się identycznie, a bot odpalony lokalnie nie ma jak wysłać na Discorda produkcyjnych linków.

---

## Uwagi

To projekt osobisty, rozwijany i utrzymywany w pojedynkę: projekt gry, silnik, backend, frontend, pipeline graficzny, balans, wdrożenie i wsparcie na żywo. Kod źródłowy pozostaje prywatny - ten dokument jest oprowadzeniem po nim. Chętnie omówię dowolną część szczegółowo.
