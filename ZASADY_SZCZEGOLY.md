# ZASADY PROJEKTU STACJA / PORTFEL — sekcje szczegółowe (uzupełnienie CLAUDE.md)

Wersja 1.5 · 2026-12-17. Ten plik nie jest wczytywany automatycznie. Rdzeń zasad jest w CLAUDE.md w tym samym katalogu; tabela „Układ zasad” w CLAUDE.md mówi, którą sekcję czytasz przed jakim rodzajem pracy. Numery sekcji są takie same jak w wersjach 1.0–1.4. Sekcje przeniesione dosłownie z wersji 1.4.

## 1. Mapa projektu (fakty, nie zgaduj)

| Repo | Rola | Na serwerze | Jak działa |
|---|---|---|---|
| anywhere | orkiestracja dnia: daily.sh (cykle 02/08/12/16/20), job.sh (zadania z kolejki), runner.sh (kolejka /opt/anywhere/queue), docker-compose.yml (bramki IB: gateway-kontra/pearls/opcje/garp/inkubator + socat 4001; usługi batch: flow-, sl-, fear-*, limity, ryzyko, inwentarz, portfel-intel, emerytura, raport), orchestrator/* | /opt/anywhere | kontenery batch budowane z /opt/portfolio montowanego jako /app; logi w /opt/anywhere/logs; wspólny bus /opt/bus. anywhere niczego nie przelicza: tylko orkiestracja (compose, daily.sh, job.sh, runner.sh, cienki wrapper w orchestrator/); kod liczący leży w portfolio |
| raporty | STACJA: panel WWW app.py (http.server + TLS, Basic Auth, PIN do zleceń), zakładki strategii, przyciski KUP/SPRZEDAJ, przełączniki configów | /opt/raporty, kontener raporty (port 8088) | zapisuje pliki zadań do kolejki anywhere; czyta i pisze /opt/anywhere/logs i /opt/portfolio. app.py to jeden plik montowany do kontenera: zmiana = zapis pliku w miejscu + `docker compose restart raporty` |
| portfolio | logika strategii: pearls/pearls_decide_v48.py (v48.6), garp/garp_monitor.py (1.10.11) + garp/garp_config.json + ibkr/garp/garp_protector.py, fear/*, ibkr/options/opcje_*, ibkr/contra/trailing_rezim_v35.py, warstwy limity/, ryzyko/, beta/, egzekucja ibkr/trade_executor.py, ibkr/trade_sell.py; dziennik DECYZJE.md, ZMIANY.md, backtesty/ | /opt/portfolio | uruchamiane w kontenerach anywhere lub na hoście (beta, portfel_intel); monitor GARP czyta garp_config.json przy każdym biegu (target_n, sell_rank_max, rotacja_dni, rotacja_kotwica, da_flaga_czerwona) |
| trading-system | skanery: docker/pearls-scanner (aem_scanner_v9.py = skaner PEARLS; od 1.11 pula P2 włączana zmienną `PEARLS_P2_MARKETS=usa` w docker-compose skanera; mom_backtest.py = silnik odniesienia PEARLS), docker/aem-gpw (skaner AEM GPW) | /opt/trading-system | obraz skanera przebudowuje workflow GitHub „Pearls Scanner Control” przy każdym skanie (`git pull`, potem `docker compose up -d --build --force-recreate`; akcja stop usuwa kontener); wynik skanu trafia na Railway; plan PEARLS czyta skan z Railway i odrzuca skan starszy niż 30 h |
| garp | ranking GARP: kod rankingu w repo; ranking liczony co tydzień w kontenerach garp-api na prod (prod :8000, dev :8001; kod w obrazie → `docker compose build` po zmianach); snapshot wysyłany na Railway (garp.up.railway.app: /api/snapshots, /api/snapshot/<data>) ostatnim krokiem workflow | prod (kontenery) + Railway | garp_monitor.py (repo portfolio) czyta ranking z Railway; snapshoty PIT2 = dane z dnia publikacji, kurs z dnia decyzji |
| pearlscanner, contrascanner | skanery pomocnicze, Railway (pearls-scanner na Railway pokazuje listy PEARLS i AEM; strona publiczna) | Railway | na stronie publicznej nigdy kwot z portfela |
| option_scanner2.0 | stary skaner opcji (zastąpiony przez ibkr/options) | | nie rozwijać |
| ai_red_team | kontrola KONTRA (/opt/ai_red_team) | /opt/ai_red_team | |

### 1.1 Komputer Marcina (Windows) — backtesty i dostawy biegów

Kod: `j:\drive\app\git\trading-system\docker\pearls-scanner` (mom_backtest.py, aem_scanner_v9.py), `j:\drive\app\git\garp`. Dane i wyniki: `j:\drive\app\trading-bus\backtests\_shared` (wspólny cache FMP, tabele parquet prices/corporate, warstwa GPW prices_eu_clean, wig_d.csv), `…\backtests\pearls` (PEARLS USA, PEARLS Polska, AEM; wyniki w `…\pearls\REJESTR`), `…\backtests\garp` (GARP; `garp\REJESTR`), `…\backtests\kontra` (KONTRA, FEAR, OPCJE). Pliki PEARLS/AEM nigdy nie trafiają do katalogów garp. Pliki `.env` na tym komputerze (np. `backtests\garp\.env`) nie są czytane ani cytowane.

Zasada: ciężkie liczenie (siatki, backtesty, przeliczenia baz) odbywa się na tym komputerze. AI dostarcza skrypty i jeden plik `.bat` z wpisanymi ścieżkami (§7.2); właściciel kopiuje pliki do `backtests\<strategia>` i uruchamia; do AI wraca mały plik wyniku (.md, .out).

## 4. Standardy kodu obowiązujące w tym projekcie

Bezpieczeństwo egzekucji

- Domyślnie fail-closed: brak danych, brak odpowiedzi brokera, brak kursu, brak pliku = STOP z kodem ≠ 0 i czytelnym komunikatem. Nigdy „liczymy dalej na pustym”.
- Przed każdym kasowaniem zlecenia: najpierw pobierz kwit/cenę i potwierdź, że nowe zlecenie da się złożyć; kasuj dopiero po sukcesie nowego albo z jawną procedurą odtworzenia.
- Po placeOrder zawsze sprawdź orderStatus i zarejestruj errorEvent. „Brak błędu” to nie „sukces”. Odrzut = kod ≠ 0.
- Zlecenia stop: zawsze z aktualną ceną rynkową; stop powyżej ceny dla SELL = błąd, nie zlecenie.
- Limity górne na ilość i wartość zlecenia w kodzie, nie tylko w panelu. Ilość i cena z panelu walidowane serwerowo względem planu i wieku planu (≤ 26 h).
- Tryb transmit tylko przez jawny parametr i jawne EXECUTE=true; każdy taki bieg wypisuje w pierwszej linii logu `TRYB: TRANSMIT konto U…` i nie może być domyślny.
- Pliki decyzji i stanu zapisuj atomowo (zapis do pliku tymczasowego + os.replace); nigdy `open(p, "w")` + json.dump.
- Nigdy nie nadpisuj pliku stanu pustym słownikiem, gdy źródło danych padło.

Czytelność dla właściciela

- Każdy moduł wypisuje na końcu jedną linię podsumowania w ustalonym formacie: `WYNIK: <OK|UWAGA|BLAD> <moduł> <co zrobił> <ile> <kod>`; markery błędów zgodne z listą _SOFT_FAIL_HINTS w anywhere/orchestrator/_common.py (dodając nowy marker, dodaj go także tam).
- Kody wyjścia: 0 sukces, 1 błąd programu, 2 dane nieaktualne/niepełne (bez planu), 3 broker niedostępny (bez planu). Nie wymyślaj innych.
- Każdy plik JSON wynikowy ma pola generated_at, version, source i, gdy dotyczy, price_src/asof dla cen. Konsument sprawdza wiek i źródło, nie tylko istnienie.
- Konfiguracja strategii zmieniana z panelu musi zostawić ślad: kto/kiedy/co/z czego na co w logu i w pliku *_config_history.jsonl.
- Konta, hosty, porty, ścieżki z ENV lub configu; literały tylko jako ostatni fallback z ostrzeżeniem w logu.
- Komentarz, który opisuje zachowanie, musi być zgodny z kodem; zmieniasz kod, zmieniasz komentarz w tej samej paczce. Numery wersji w nagłówku pliku i w stałej VERSION identyczne.
- Rozwiązania działają same z harmonogramu (etap w daily.sh, zadanie job.sh); nic nie wymaga od właściciela ręcznego wpisywania wartości ani ręcznego uruchamiania. Nowe automatyczne biegi jako etap w daily.sh, nie osobne wpisy w cronie ani własne mechanizmy obok.

Styl

- Python 3.11, bez nowych zależności bez zgody; wersje w requirements*.txt przypięte (pakiet==x.y.z), w szczególności ibapi/ib_insync.
- Funkcje do 60 linii, bez globalnego stanu w nowym kodzie; istniejącego stylu nie przepisuj.
- Bash: `set -euo pipefail` w nowych skryptach; w istniejących nie zmieniaj trybu bez zgody.
- Nazwy w języku dotychczasowym pliku (polski bez znaków w identyfikatorach, jak w repo).

## 5. Testy i backtesty: co jest dowodem

### 5.1 Testy techniczne (każda paczka B i C)

```
python3 -m py_compile <każdy zmieniony .py>
bash -n <każdy zmieniony .sh>
python3 -c "import json;json.load(open('<każdy zmieniony .json>'))"
```

Plus uruchomienie modułu na danych z serwera w trybie bez brokera / bez zleceń:

- GARP: `GARP_NO_IB=1 GARP_POSITIONS_FILE=<plik z pozycjami> python3 garp/garp_monitor.py` → garp_analysis.json w katalogu testowym, porównaj plan, params.budget_usd, params.usdpln; monitor czyta garp_config.json przy każdym biegu (W4 od 1.11: target_n 10, sell_rank_max 35, rotacja_dni 14, rotacja_kotwica 2026-10-12, da_flaga_czerwona "0"); powody SPRZEDAJ: „rank NN > 35” albo „ponad koszyk 10”.
- GARP protector: `python3 ibkr/garp/garp_protector.py` bez EXECUTE=true (DRY) → tabela pozycji z kolumną „Cena” bez „—”.
- PEARLS: `python3 pearls/pearls_decide_v48.py` (v48.6) na lokalnym aem_analysis.json i pliku skanera → trade_pearls.json; sprawdź, że przy pustej kolumnie GARP plan to STOP, nie SPRZEDAJ; filtr zapasu FMP bez warunku Perf.6M > 0. Skaner: z `PEARLS_P2_MARKETS=usa` zapytanie bez Perf.6M > 0, limit 500 po progach, giełdy NYSE/NASDAQ/AMEX w jednym `where()`; bez tej zmiennej zachowanie jak przed 1.11 (testy paczki STRATEGIE_3110).
- FEAR: `python3 fear/fear_dzien.py --offline --out /tmp/x` na magazynie; fear_zlecenia.py z FEAR_NOGA=odczyt i --bez_ib gdzie dostępne.
- OPCJE: `python3 opcje_zlecenia.py --tryb whatif --logs <kopia logs>`; nigdy --tryb transmit w teście.
- STACJA: `python3 -c "import ast;ast.parse(open('app.py').read())"` i start lokalny `STACJA_PASS=x STACJA_PIN=y python3 app.py` na kopii logów; sprawdź adres, który zmieniałeś, przez `curl -k -u`.
- Warstwy: `LOG_DIR=/tmp/t PORTFOLIO_DIR=<kopia> python3 limity/limity.py` (analogicznie ryzyko, beta, portfel_intel, inwentarz, emerytura) → plik wynikowy i kod wyjścia.

Wynik testu wklejasz do raportu paczki: komenda, kod wyjścia, ostatnie 10 linii wyjścia, oraz diff pliku wynikowego przed/po zmianie (co się zmieniło i dlaczego to oczekiwane).

W repo nie ma dziś katalogu tests/. Każda paczka B dodaje co najmniej jeden test smoke w tests/test_<moduł>.py (pytest, bez brokera, na plikach z tests/dane/), który odtwarza błąd przed poprawką i przechodzi po niej. Test nie może wymagać sieci. Instalator (§7.1) może zamiast tego nieść własne testy (`--testy`) uruchamiane na serwerze przed i po wdrożeniu.

### 5.2 Backtest (każda zmiana poziomu A)

Werdykt dla każdej strategii: reguła Marcina z §13 (siatka wszystkich parametrów na wszystkich dniach startu; C_min co najmniej +0,05 wobec obecnego; wobec indeksu zysk ≥ indeks − 1 pp i spadek nie głębszy niż 1,25 × spadek indeksu, ok. 0,5 pp nie dyskwalifikuje; jak najmniej zmian). Sita z wersji 1.1 (Calmar w ≥ 3 z 4 startów, „++/+” po ΔCAGR, C_min ≥ 0,5) nie obowiązują.

| Strategia | Silnik odniesienia i dane | Ustawienie obowiązujące i wynik (ZMIERZONE) | Wobec indeksu | Źródło |
|---|---|---|---|---|
| PEARLS USA v48.18 — **P2 z filtrem VIX i limitem sektora: decyzja 25.12.2026, wdrożone 27.12.2026, pierwsza rotacja 11.01.2027** | liczenie najbliżej konta: rotacja w stałych terminach co 28 dni, kursy z dywidendami, zakup na zamknięciu następnej sesji, dane po poprawkach z 27.12.2026 (sektor z dnia decyzji, mapa główna), okres 2012-07-01 … 2026-12-18, 4 dni startu, koszt 0,1 % od strony | P2 (slope 210, IV ≥ 15, bez warunku Perf.6M > 0 (Perf.6M dalej ustala kolejność do limitu 500), limit 500 po progach płynności (kurs, wolumen, obrót 30 i 90 sesji, kurs/ATR14), pula 100, 10 spółek, sprzedaż poniżej 20. miejsca, rotacja co 28 dni od 21.09.2026, równe kwoty, brama GARP pełna (w teście historia N20, D-PEARLS-2026-12-04-1), kandydaci NYSE/NASDAQ/NYSE American, bez SL) i dwie zmiany: rotacja tylko, gdy VIX z zamknięcia poprzedniej sesji < 19 (inaczej czeka na pierwszą taką sesję), oraz najwyżej 3 spółki z sektora przy zakupie, razem z trzymanymi, bez wymuszonej sprzedaży. Wynik: 32,63 % / −36,44 % / C_min 0,823 wobec samego P2 28,26 % / −49,63 % / 0,517 → LEPSZY (+0,306). Przy innych wersjach danych o sektorach C_min od 0,723 do 0,880. Liczenie główne raportu (bez dywidend, przesuwane terminy): 29,91 % / −33,37 % / 0,888 wobec 29,01 % / −52,31 % / 0,501; liczb z tych dwóch liczeń nie porównywać ze sobą. Ustawienie wybrano po obejrzeniu tych samych danych | SPY ze stopą całkowitą: 14,27 % / −31,83 % → progi 13,27 % / −39,79 %; obecne ustawienie przechodzi, samo P2 nie (spadek) | DECYZJE.md D-PEARLS-2026-12-25-1; `backtests\audyty\PEARLS_USA_OCHRONA_DECYZJA_20261223_2300\RAPORT_PEARLS_USA_P2_i_AEM_Slope_KONTYNUACJA_po_poprawkach_27_12_2026.md` (27.12.2026 13:02, wiersz 5b); wybór P2 i jego dawne liczby (26,48 % / −37,61 % / 0,671, starsze dane i liczenie): D-PEARLS-2026-10-31-1 |
| GARP 2.0 — **U3 od 23.11.2026; punktacja nr 913231 od rankingu z 13.12.2026** | silnik testu okna GARP (`g38_silnik.c`; wersje sektorów: `g39_silnik.c`), ranking W37 = pełna punktacja jak na koncie; obok W30 = ten sam ranking bez zmiany prognoz w latach 29.04.2018–21.03.2021 (główny w badaniach, bo dla prognoz z tych lat nie ma dowodu dostępności); dane do 18.12.2026 od 2012-07-01, 4 dni startu, transakcja na zamknięciu dnia rotacji, koszt 0,1 % od strony | U3: 10 spółek, sprzedaż poniżej 25. miejsca, rotacja co 2 tygodnie (kotwica 12.10.2026; najbliższa 4.01.2027), limit sektora 5, M7 dopuszczone, kandydaci z pierwszych 50 miejsc, najpierw spółki w korekcie (Stoch < 40), brama korelacyjna i filtr D/A przy kupnie wyłączone, 9 analityków = flaga pomarańczowa, bez SL, równe kwoty (od 28.12.2026 budżet = wartość konta, paczka GARP_BUDZET_KONTO v3; wcześniej stała kwota). Punktacja: 13 pól + 34 pkt × percentyl zmiany prognoz zysku z 26 tygodni, liczonej wobec kursu akcji, z czyszczeniem skoków DoltHub. Wynik na rankingu konta W37: 18,58 % / −43,81 % / C_min 0,413; z sektorami z dnia decyzji (mapa główna) 18,11 % / −43,84 % / 0,393. Na W30: 19,45 % / −33,94 % / 0,559 (mapa główna 18,87 % / −34,57 % / 0,557). Test sprzedaje spółkę poniżej 5 mld USD albo 10 USD w najbliższej rotacji; na koncie ta reguła działa dopiero po wdrożeniu paczki GARP_PROG | SPY ze stopą całkowitą: 14,23 % / −31,83 % → progi 13,23 % / −39,79 %; **na rankingu konta W37 U3 nie mieści się w granicy spadku** (także z tolerancją 0,5 pp), na W30 przechodzi | DECYZJE.md D-GARP-2026-11-22-1, D-GARP-2026-12-15-3, D-GARP-2026-12-16-1; próg 35 → 25: `garp/garp_config_history.jsonl` 23.11.2026 16:53; `backtests\audyty\GARP_FILTR_3_OKRESY_20261225_1920\DROGA_KONTO_JAK_TEST.md` (rozdz. 1) i `ODPOWIEDZ_SEKTORY_GARP.md`; dawne W4: D-GARP-2026-10-31-1 |
| AEM (GPW) — **B: decyzja 29.10.2026, do wykonania (najwcześniej rotacja 27.11.2026; status w DECYZJE.md)** | aem_siatka.py / aem_parametry.py (szybka kopia z mostem do mom_backtest.py; audyt ChatGPT w 3 etapach 28.10), dane `_shared\prices_eu_clean`, okres 2012-07-01 … 2026-08-30, 4 dni startu (koniec miesiąca 0–3), koszt 0,1 % od strony w teście (na rachunku prowizja 0) | B: IV przy kupnie ≥ 30, IV przy trzymaniu ≥ 10, momentum ≥ 20, 8 spółek, sprzedaż poniżej 8. miejsca, rotacja na koniec miesiąca, wagi AEM (udział ∝ IV, widełki 1 pp), bez Perf.6M, wykluczenie spółek pod wezwaniem (od pierwszej informacji do 6 miesięcy po). Wynik: 29,19 % / −30,67 % / C_min 0,968 (bez wykluczenia wezwań 28,96 / −31,72 / 0,950) wobec dawnego AEM (IV 20/20, momentum 20, 10 spółek, sprzedaż poniżej 10.) 23,42 % / −40,07 % / 0,542 → LEPSZY (+0,43). Informacyjnie (jeden okres, nie werdykt, aem_2026.py): 2025: dawne 56,97 % / B 71,55 %; 2026 do 30.08: dawne 49,51 % / B 43,05 % (kupno po następnym zamknięciu: 35,40 % / 28,91 %) | WIG (koniec miesiąca, te same niedziele): 9,75 % / −42,26 % → progi 8,75 % / −52,82 %; B i dawne przechodzą | `pearls\REJESTR\aem_siatka_20261028_0044_kombinacje.csv`, `aem_wezwania_20261029_2320.md`, `aem_2026_20261102_0044.md`; PBO informacyjnie: `aem_pbo_20261029_1621.md` |
| PEARLS Polska — **nie handlowana, tylko widok** (Railway, opcja slope) | mom_backtest.run na puli PEARLS Polska z aem_parametry.py (reguły PEARLS na GPW bez bramy GARP) i siatka pearls_pl_siatka.py (kopia z mostem), okres 2012-07-01 … 2026-08-30, 4 dni startu | Obecne: slope 210, IV ≥ 15, Perf.6M > 0, 10 spółek, sprzedaż poniżej 20., co 4 tygodnie, równe kwoty: 24,99 % / −40,56 % / C_min 0,604. W2 (jak obecne, ale sprzedaż poniżej 10. i co 2 tygodnie): 32,13 % / −38,55 % / 0,845 → LEPSZY (+0,241); decyzja 31.10: tylko do widoku, bez handlu i bez zmian w kodzie | WIG (co 4 tyg.): 9,80 % / −42,26 % → progi 8,80 % / −52,82 %; oba przechodzą | `pearls\REJESTR\pearls_pl_siatka_20261030_0922.md` + `_kombinacje.csv`; DECYZJE.md (wpis D-PEARLS-2026-10-31-1, „Inne decyzje”); PBO informacyjnie: `pearls_pl_pbo_20261030_1704.md` |
| FEAR (KONTRA) — **F4: decyzja 2.11.2026, kod wgrany 3.11; wariant F4_UCITS w STACJI włącza Marcin (status w DECYZJE.md)** | karta EODHD ścieżką AU11c (`sprawdz_b15` v1.2: %B z jawnego okna float64, bez serii z kursem > 1 mln USD); siatka `fear_siatka.py` (ChatGPT, 4 032 kombinacje × 5 faz × 3 okna), dowód `dowod_fear.py` v1.0 (Claude, 2.11: 12 z 12 porównań faz, 3 997 z 3 997 transakcji 1:1); produkcja: `fear_silnik.py` v1.2, `fear_dzien.py` v1.3, `fear_zlecenia.py` od v1.6, most `most_fear_f4.py` | F4: 4 spółki na transzę, trzymanie 30 / odstęp 5 sesji (6 transz), VIX wejście 30 / wyjście 25, okno %B 10 sesji, bez limitu sektora, w spokoju Nasdaq-100 UCITS (CNDX) sterowany zmiennością 20 % z dźwignią do 1,5, pula: kurs ≥ 5 USD i obrót 90 sesji ≥ 10 mln USD. Wynik (średnia z 5 faz / najgorszy spadek / C_min), okno 2000–2026 (werdykt): 16,35 % / −54,27 % / 0,293 wobec B6_UCITS (3 spółki, trzymanie 20 / odstęp 10, VIX 22/20, %B 15) 13,51 % / −75,78 % / 0,167 → LEPSZY; 2010–2026: 21,43 % / −26,41 %; 2000–2009: 8,21 % / −54,27 %. Limit spadku −40 % z 19.10: Marcin 2.11 zaakceptował spadek F4. Wiersz z wersji 1.2 (B6_UCITS 2010–2026 20,35 % / −43,14 %, AU11c) zastąpiony; historia w DECYZJE.md | SPY TR 2000–2026: 8,33 % / −55,19 % → progi 7,33 % / −68,99 %; F4 przechodzi we wszystkich 3 oknach, B6_UCITS nie | DECYZJE.md D-FEAR-2026-11-02-1; `kontra\fear\siatka_20261102_002459\fear_siatka_kombinacje.csv`; `kontra\fear\dowod_20261102_1141`; `backtesty/fear/2026-11-02_siatka_f4.md`; PBO informacyjnie 0,0996 |
| OPCJE — **O1414: decyzja 3.11.2026, kod wgrany 3.11; wariant O1414 w STACJI włącza Marcin (status w DECYZJE.md)** | siatka 1 728 kombinacji (ChatGPT, 1.11), silnik krok4i / krok4l, model wejścia L10 (sygnał i ranking z dnia d, zlecenie w następnej sesji po środku − 0,09 USD), pula u300, okno 2023-10-02 … 2026-09-25, 4 starty; dowód z 2.11 (Claude: mosty krok 4l 2 z 2 i siatki 20 z 20, 3 610 z 3 610 transakcji 1:1); produkcja: `opcje_silnik.py` v1.6, `opcje_zlecenia.py` v1.2, most `most_o1414.py` | O1414: bull put spready tylko w strachu VIX 25/22 (stan z zamknięcia dnia poprzedniego), delta short 0,20 (pasmo ±0,05), DTE 45 (30–70), szerokości 10/5/15/20, kredyt 7–50 % szerokości, TP 50 % zysku, trzymanie do wygaśnięcia, bez SL, najwyżej 3 nowe dziennie i 20 otwartych, 1 spread na spółkę, depozyt ≤ 30 % konta; poza strachem wolne środki w funduszu S&P 500 UCITS (noga CSPX w planie, zlecenie ręcznie w IBKR). Wynik: 28,37 % / −15,69 % / C_min 1,769 wobec A_DELTA (wejście w każdej sesji, delta short 0,13, TP 70 %, zamknięcie przy delcie short −0,40) −2,95 % / −33,03 % / −0,276 → LEPSZY. Najgorsze wypełnienia (wejście 0,15 USD, wyjście 0,20 × H): 25,26 % / −15,87 % / 1,587. Wiersz z wersji 1.2 (A, A_DELTA, B22) zastąpiony; historia w DECYZJE.md | SPY TR w oknie: 23,49 % / −18,76 % → progi 22,49 % / −23,44 %; O1414 przechodzi | DECYZJE.md D-OPCJE-2026-11-03-1; `kontra\opcje\siatka_20261101_134026_390304`; dowody `kontra\opcje\dowod_20261102_1148`, `dte_20261102_1237`, `koszt_20261102_2130`; `backtesty/opcje/2026-11-03_siatka_o1414.md` |

Uwagi do tabeli (wersja 1.2)

- GARP, historia liczb. Wyniki badań z 21–22.10 (garp_badanie v1.1–v1.2.2: BAZA PROD_2010 na PIT 15,76 % / −35,71 % / Calmar 0,446; po decyzjach z 22.10 16,64 % / −30,50 % / 0,546) i uwagi z wersji 1.1 o wycenie zamrożonej pozostają historią badania; odniesieniem jest siatka z 30.10 (PIT2) i wpis D-GARP-2026-10-31-1. Liczb z wyceny zamrożonej nie używać. Most do rejestru 22.09 jest NIEZGODNY (inne dane); liczb bezwzględnych nie przenosić między biegami na innych danych.
- GARP, przejście 9.11: monitor zostawia najwyżej 10 trzymanych z rangą ≤ 35 i nie dokupuje ich do nowej kwoty (budżet / 10); gotówka ze sprzedaży czeka na kolejne zakupy. Decyzja o wyrównaniu należy do właściciela.
- PEARLS USA, przejście: pierwsza rotacja z P2 16.11.2026.
- AEM, przejście: skład B na rachunku przy rotacji na koniec miesiąca; status w DECYZJE.md.
- OPCJE, dzień wejścia. Wyniki z wejściem w dniu sygnału (4e–4i, np. A na obu pulach razem +66,1 % / −14,3 %) są zawyżone: trzy pierwsze spready dnia w rankingu tracą do następnej sesji średnio o 21,6 pp więcej niż pozostali kandydaci (krok4l, t = −22,3). Te wyniki nie są odniesieniem. Każdy nowy bieg OPCJE w modelu L10.
- FEAR i OPCJE, przejście: kod F4 i O1414 jest wgrany (3.11); wariant w STACJI (FEAR → TWÓJ WARIANT, OPCJE → TWÓJ WARIANT, PIN) przełącza Marcin, do tego czasu działa wariant dotychczasowy. Stan aktywacji sprawdzaj w DECYZJE.md i w konfiguracji, nie w tym dokumencie.
- GARP, prognozy analityków (13.11, HIPOTEZA do sprawdzenia): składniki `rev_2y` i `eps_2y` w snapshotach wstecznych są liczone z kopii `analyst-estimates` pobranej w dniu przeliczenia, bez stanu na dzień decyzji; PIT2 tego nie zmienia (sprawozdania — tak). Do czasu wyniku `garp_prognozy_test` liczby GARP W4 i bramy GARP w PEARLS podawaj z tym zastrzeżeniem; wpis w DECYZJE.md (GARP, 13.11).

Zasady backtestu:

- Ten sam silnik, te same dane, te same daty co wynik obowiązujący. Test parametrów: siatka wszystkich parametrów naraz, każda kombinacja na wszystkich dniach startu (§13), nie „jeden parametr przy reszcie bez zmian”. Cała dostępna historia w jednym oknie, bez holdoutu.
- Raport porównawczy: tabela obecne obok nowego (każdy parametr osobno, CAGR i spadek obecny i nowy, C_min, wynik wobec indeksu, parametry bez zmian), rozkład po dniach startu, liczba transakcji. Jedna liczba bez rozkładu po startach nie jest wynikiem.
- Werdykt wyłącznie regułą z §13. Różnica rzędu 0,5 pp CAGR albo 1 pkt spadku nie uzasadnia zmiany („błąd pomiaru”): zmieniamy, gdy trzeba, nie dla kilku setnych; rekomendacje spójne, nie „raz tak, raz tak”.
- Jeden okres (np. rok 2025 albo 2026) to informacja, nie werdykt. Werdykt = C_min z całej historii.
- Zapisujesz: komendę, wersje skryptów, pliki danych, datę, wynik w REJESTR na komputerze Marcina (`.md` + `_kombinacje.csv`) i wpis w `backtesty/<strategia>/<data>_<opis>.md` w repo portfolio. Bez wpisu backtest nie istnieje.
- Nie łączysz zmiany reguły z poprawką techniczną w jednej paczce.
- Produkcja ≠ backtest w znanych miejscach (PEARLS: pula skanera 500 po progach od 1.11 wobec pełnej historii w teście, ceny z dywidendami, 250 vs 210 sesji; GARP: sizing stały, stop ciągły; FEAR: kalendarz 450 dni, LSE; AEM: wykonanie po kursie sygnału w teście, na żywo po następnym zamknięciu — stąd scenariusz S2 w aem_2026.py). Każda nowa rozbieżność musi być wpisana do tabeli rozbieżności w raporcie strategii, zanim trafi na produkcję.

## 7. Paczka wdrożeniowa (format dostarczania zmian)

Katalog paczki/<RRRR-MM-DD>_<id>_<krótki-opis>/ zawierający:

```
README.md          opis: cel, poziom A/B/C, ustalenia zamykane (id), co może się zepsuć, jak cofnąć
zmiany.diff        git diff --no-index <stary> <nowy> dla każdego pliku (jeden plik diff)
pliki/             pełne nowe wersje zmienionych plików w ścieżkach repo (np. pliki/portfolio/garp/garp_monitor.py)
sha.txt            dla każdego pliku: sha256 PRZED (z serwera) i PO; właściciel porównuje przed wgraniem
testy.md           komendy z 5.1/5.2, kody wyjścia, wklejone wyjścia, diff plików wynikowych
wdrozenie.sh       komendy krok po kroku (bez wykonania przez AI); każda z komentarzem co robi
sprawdzenie.sh     komendy potwierdzające po wdrożeniu + oczekiwany wynik każdej
cofniecie.sh       komendy przywracające stan sprzed (z kopii zapasowych tworzonych w wdrozenie.sh)
```

Zasady wspólne dla każdej formy paczki:

- Przy każdej dostawie kodu pełna lista komend do wdrożenia i testu, gotowa do wklejenia, z oczekiwanym wynikiem każdej kontroli.
- Poprawki do systemu jako gotowy skrypt do wdrożenia, nie jako opis zmian do zrobienia.
- Każdą dostawę pliku z repo nakładasz na aktualną wersję z gita (równolegle idzie wiele zadań), nigdy na bazę z poprzedniej paczki; przed podmianą porównanie z tym, co jest na serwerze.
- W zipie tylko pliki, do których są komendy.
- Nowy moduł strategii wchodzi w miejsce istniejącego toru tej strategii (te same usługi `flow-<strategia>` / `sl-<strategia>`, ten sam etap daily i zadanie job.sh, wrapper w orchestrator/), bez nowych katalogów, obrazów, etapów, zadań ani wpisów w cronie. Strategie są osobnymi bytami („FEAR to FEAR, a OPCJE to OPCJE”).
- Wdrożenie zmiany strategii obejmuje wszystko, co ją obsługuje: oba skanery na Railway (listy aktualne) i STACJĘ (rebalans i obsługa), nie tylko plik decyzji.
- Każda shellowa „wklejka” idzie prosto na produkcję: składnia sprawdzona przed dostawą (`bash -n` na dokładnie tym bloku, `ast.parse` na osadzonym pythonie).

### 7.1 Forma równoważna: instalator (stosowana od 1.11, paczka STRATEGIE_3110)

Jeden skrypt `wdroz_<id>.py` w zipie z instrukcją WDROZENIE.md, uruchamiany przez właściciela na serwerze, z trybami: `--sucho` (pokazuje każdą zmianę i sprawdza kotwice, nic nie zapisuje), `--tylko=<część>` (części niezależne, każda osobno), `--testy` (testy na serwerze przed i po), `--cofnij` (przywraca z kopii), opcjonalnie `--porownaj` (żywe dane). Instalator robi kopię w `~/kopie_wdrozen/<id>_<część>_<czas>`, zmienia tylko dopasowane fragmenty (fragment musi wystąpić dokładnie raz, inaczej STOP), kompiluje, dopisuje wpisy w ZMIANY.md i DECYZJE.md (raz, ze znacznikiem paczki), nie commituje. Spełnia wszystko, co układ katalogu paczki: kopia, test, cofnięcie, sumy w logu instalatora, komendy z oczekiwanym wynikiem w WDROZENIE.md. Zalecany dla zmian w kilku plikach na serwerze (kanał PLIKI); kanał GIT bez zmian.

### 7.2 Biegi na komputerze Marcina (backtesty, przeliczenia)

Jeden plik `.bat` (CRLF) z wpisanymi wszystkimi ścieżkami (BT, KOD, SHARED, PEARLS/GARP/KONTRA jak w §1.1), logiem, zatrzymaniem przy błędzie i `pause` na końcu; nie bloki do wklejania do cmd. Bat sprawdza obecność plików i wersje skryptów (po sumach w pliku bat, nie w rozmowie), składnię, biblioteki; uruchamia skrypt z przekierowaniem do `.out` i `.log`; na końcu `findstr` wypisuje linie MOST / KONTROLA / WYNIK / WNIOSEK / zapisano. Skrypt: tylko czyta dane, zapisuje raport do REJESTR, bez internetu; czas podany przed startem (szacunek po pierwszym biegu); mosty do poprzednich wyników przed liczeniem wniosków (niezgodny = STOP). Właściciel kopiuje pliki do `backtests\<strategia>` i stamtąd uruchamia; bat nie wymaga osobnego katalogu dostawy. Do AI wraca `.md` z REJESTR albo wklejony wynik z okna.

Dwa kanały wdrożenia na serwer, właściciel wybiera w zleceniu:

Kanał GIT (zalecany dla poziomu A i dla zmian w wielu plikach)

- AI przygotowuje gałąź lokalnie w nazwie audyt/<id> lub zmiana/<opis>, ale nie commituje i nie pushuje; dostarcza zmiany.diff i treść commita w README.md (format: `<repo>: <co> (<id ustaleń>)` + 3–6 linii „dlaczego/co testowano/jak cofnąć”).
- Właściciel: `git -C /opt/<repo> fetch && git checkout <gałąź>` po własnym commicie i pushu z maszyny roboczej, albo `git apply zmiany.diff` na serwerze.
- Sprawdzenie zmian przed wgraniem: `git -C /opt/<repo> diff --stat` i `git diff` muszą zgadzać się z zmiany.diff (ta sama liczba plików i linii).
- Repozytoria edytowane na Windows i wdrażane na Railway przez push (skanery): pełny poprawiony plik do podmiany, nie skrypt-łatka.

Kanał PLIKI (zalecany dla pojedynczych poprawek poziomu B/C na serwerze)

```
# 1. porównanie przed wgraniem (musi zgadzać się z sha.txt kolumna PRZED)
sha256sum /opt/portfolio/garp/garp_monitor.py | cut -c1-12
# 2. kopia zapasowa z datą
cp -a /opt/portfolio/garp/garp_monitor.py /opt/portfolio/garp/garp_monitor.py.bak.$(date +%Y%m%d%H%M)
# 3. wgranie (scp/rsync z maszyny roboczej do ścieżki repo na serwerze)
# 4. sprawdzenie po wgraniu (musi zgadzać się z kolumną PO)
sha256sum /opt/portfolio/garp/garp_monitor.py | cut -c1-12
# 5. kompilacja
python3 -m py_compile /opt/portfolio/garp/garp_monitor.py
```

Komendy aktywujące zmianę (wybierz właściwe, nie wszystkie):

```
# STACJA (raporty/app.py): plik montowany do kontenera — restart wystarczy; przebudowa tylko gdy zmienił się Dockerfile/requirements
cd /opt/raporty && docker compose restart raporty && sleep 5 && docker compose logs --tail=30 raporty

# moduły w /opt/portfolio uruchamiane w kontenerach anywhere: kod jest montowany, wystarczy następny bieg;
# gdy zmienił się Dockerfile/requirements: przebudowa konkretnej usługi batch
cd /opt/anywhere && docker compose --profile batch build flow-garp   # (albo sl-garp, flow-opcje, fear-zlecenia, limity, ryzyko …)

# skrypty anywhere (daily.sh, job.sh, runner.sh): bez restartu; sprawdź składnię i uprawnienia
bash -n /opt/anywhere/daily.sh && ls -l /opt/anywhere/daily.sh

# skaner PEARLS (trading-system/docker/pearls-scanner): zmiany w gicie przed skanem (cd /opt && ./sync_git.sh);
# workflow skanu robi git pull i przebudowuje obraz; nowa lista od razu: GitHub → Actions → Pearls Scanner Control → scan, prod

# zmienne .env: po edycji restart usług, które je czytają
cd /opt/anywhere && docker compose --profile batch config | grep -c NAZWA_ZMIENNEJ   # czy weszła
cd /opt/raporty  && docker compose up -d raporty                                      # STACJA czyta .env przy starcie

# bieg próbny bez zleceń na serwerze (przykłady; EXECUTE nigdy =true w sprawdzeniu)
cd /opt/anywhere && ./job.sh fear-odczyt
cd /opt/anywhere && docker compose --profile batch run --rm -e GARP_NO_IB=1 flow-garp
cd /opt/anywhere && docker compose --profile batch run --rm sl-garp            # DRY protector
```

Potwierdzenie po wdrożeniu (do sprawdzenie.sh), zawsze:

```
tail -50 /opt/anywhere/logs/<moduł>_*.log | grep -E "WYNIK:|STOP|BLAD|✗|✅"
jq '.version,.generated_at' /opt/anywhere/logs/<plik_wynikowy>.json   # lub /opt/portfolio/...
grep -n "<marker nowego zachowania>" /opt/anywhere/logs/<moduł>_*.log
```

Jeśli którykolwiek wynik różni się od oczekiwanego w sprawdzenie.sh, właściciel uruchamia cofniecie.sh (albo `--cofnij`) i zgłasza AI pełne wyjście. AI nie proponuje „poprawki poprawki” bez przeczytania tego wyjścia.

Czego nie wolno w paczce: zmian praw chmod 777, kasowania plików w /opt/anywhere/logs, edycji .env bez osobnego punktu w README, zmian docker-compose.yml bramek IB, uruchamiania z EXECUTE=true, SL_TRANSMIT=true, FEAR_EXECUTE=true lub --tryb transmit, zmian w SPCX.

## 10. Szablon zlecenia (właściciel → AI)

```
ZLECENIE <id> (<data>)
Obszar: <repo/plik/strategia>
Poziom: A / B / C   (jeśli nie wiesz, wpisz „ustal”)
Co ma się zmienić (jednym zdaniem):
Dlaczego (ustalenie z audytu lub obserwacja):
Czego nie ruszać:
Kanał wdrożenia: git / pliki / instalator / bat (komputer Marcina)
Oczekiwany dowód: test DRY / test §13 / oba
Termin i budżet (opcjonalnie):
```

## 13. Testy strategii — standard „raz na zawsze” (ustalenia 27–31.10.2026)

Ten sam standard dla każdej strategii (PEARLS USA, GARP, AEM, PEARLS Polska, FEAR, OPCJE). O przyjęciu albo odrzuceniu strategii lub zmiany decydują wyłącznie reguły właściciela spisane poniżej. AI nie dokłada własnych bramek; dodatkowy próg tylko wtedy, gdy ma oparcie w literaturze naukowej (ze źródłem) i właściciel go zatwierdzi; do tego czasu taki sprawdzian (np. PBO) pokazywany wyłącznie jako informacja.

Zakres testu

- Wszystkie parametry strategii naraz w siatce kombinacji (nie każdy osobno przy reszcie bez zmian: „jak filtruję spółki, to sprawdzam je dla wszystkich filtrów i potem kupuję za realne pieniądze”).
- Każda kombinacja na wszystkich dniach startu (koniec miesiąca 0–3 do werdyktu; co R tygodni dni rozłożone równo; wszystkie dni informacyjnie). Cała dostępna historia w jednym oknie, bez holdoutu.
- Silnik: oryginalny silnik właściciela (mom_backtest.py, garp_protokol.py, fear_silnik.py, krok4i) albo szybka kopia z mostem 1:1 do niego: ta sama liczba (CAGR, spadek, transakcje, wycena końcowa) na próbie biegów, tolerancja spisana przed biegiem; most niezgodny = STOP, nie wynik. Mosty także do poprzednich biegów i do pliku siatki, z którego wzięto decyzję.
- Produkcja ≠ backtest: rozbieżności spisane w tabeli (§5.2); scenariusz wykonania bliższy życiu (np. kupno po następnym zamknięciu) liczony obok jako informacja.

Miary i reguły

- Zysk roczny = CAGR; spadek = największe obsunięcie kapitału; C dnia startu = CAGR / |spadek|; C_min = najgorszy dzień startu.
- Zmiana parametru (reguła z 28.10): d = C_min(kombinacja) − C_min(obecne); d ≥ +0,05 LEPSZY, d ≤ −0,05 GORSZY, inaczej TAK SAMO.
- Wobec indeksu (zasada z 29.09, liczby z 28.10): średni zysk roczny z dni startu co najmniej indeks − 1 pp i najgorszy spadek nie głębszy niż 1,25 × najgorszy spadek indeksu; indeks ze stopą całkowitą na tych samych datach (USA: SPY TR; GPW: WIG). Różnica rzędu ok. 0,5 pp nie dyskwalifikuje.
- Wybór ustawienia (30–31.10; doprecyzowanie właściciela 28.12.2026, DECYZJE.md D-ZASADY-2026-12-28-1): ustawienie przechodzi, gdy ma C_min wyższe co najmniej o 0,05 od obecnego i zysk nie niższy; tylko kombinacje przechodzące wobec indeksu. Przy kontach pasywnych zdanie „zysk nie niższy” nie obowiązuje: ustawienie o płytszym spadku i niższym zysku można brać pod uwagę. „Mniej zmian” rozstrzyga tylko między ustawieniami, które różnią się w granicach błędu pomiaru (ok. 0,5 pp zysku, 1 pkt spadku, C_min poniżej 0,05): wtedy wygrywa mniejsza liczba zmienionych parametrów wobec obecnego ustawienia i sposobu liczenia, a w jej obrębie najwyższy zysk. Ustawienie wyraźnie lepsze, nawet z większą liczbą zmian, AI pokazuje właścicielowi jako rekomendację w tabeli: obecne, ustawienie z najmniejszą liczbą zmian i ustawienie lepsze obok siebie; decyduje właściciel. Nie zmieniamy dla ok. 0,5 pp CAGR albo 1 pkt spadku („błąd pomiaru”); gdy trzeba, zmieniamy wszystko — rekomendacje spójne.
- Karta zmiany (właściciel 29.12.2026, DECYZJE.md D-ZASADY-2026-12-29-1): zmiana, która wpływa na to, co konto kupuje, sprzedaje albo trzyma (ustawienie strategii, skład albo udziały konta pasywnego, reguła zakupu, sprzedaży albo wykluczenia, punktacja rankingu, program albo konfiguracja licząca plan zleceń), wchodzi wyłącznie przez kartę zmiany. Karta to jedna tabela: co się zmienia (obecne → nowe, z parametrami obu), konto, od kiedy, wynik testu obecnego i nowego ze źródłem, reguła właściciela, co osłabia wynik (sąsiedzi, próba losowa, placebo, pojedynczy epizod, pojedyncza spółka albo fundusz), koszt jednorazowy z podatkiem jako procent konta, co trzeba zrobić na koncie i w programie, jak cofnąć, drugie liczenie, czego nie sprawdzono. Słowa właściciela „tak”, „ok”, „działaj”, „rób” w rozmowie oznaczają zgodę na badanie, na listę testów albo na przygotowanie karty, nigdy zgodę na taką zmianę. Zmiana obowiązuje dopiero po słowach „zatwierdzam” z nazwą karty (KZ-<strategia albo konto>-<data pierwszego użycia>-<numer>); bez tego AI nie przygotowuje ani nie podaje wklejki zmieniającej plan zleceń. Karta dotyczy jednego reżimu podatkowego: IKE + IKZE razem albo rachunek XTB osobno. Narzędzia kontrolne, raporty, napisy, dane do testów i dokumenty idą jak dotąd (audyt i wklejka). Wzór: `backtests\garp\GARP_W14\N17\KARTA_ZMIANY_WZOR.md`.
- Jeden okres (rok, kilka miesięcy) to informacja, nie werdykt. Werdykt = C_min z całej historii.
- Wniosek raz podany nie jest odwoływany; nowy bieg zaczyna się mostem do poprzedniego.

Raport z testu

- Zestawienie, co i jak wpływa na zysk roczny: dla każdej wartości parametru średnia ze wszystkich kombinacji z tą wartością oraz zmiana pojedyncza (reszta jak obecnie); kolejność od największego wpływu.
- Tabela obecne obok nowego: każdy parametr osobno, CAGR i spadek obecny i nowy, C_min, wobec indeksu, parametry bez zmian; rozkład po dniach startu; sąsiedzi w siatce (informacyjnie).
- Słownik parametrów strategii (co oznacza, testowane wartości, obecne) na początku raportu; parametry przy każdej nazwie ustawienia.
- Pliki: `<strategia>_siatka_<data>.md`, `_kombinacje.csv` (wiersz na kombinację, wszystkie dni startu), `_najlepsze.csv`, `_dni.csv` w REJESTR; wpis w backtesty/ repo portfolio.

Audyt i wykonanie

- Test strategii sprawdza niezależny audytor w 3 etapach: czyste okno Claude albo inny model. Kod, który wchodzi na konto, sprawdza model innego producenta niż ten, który go napisał. Na razie (od 25.12.2026, do wskazania modelu innego producenta) kod na konto sprawdza czyste okno Claude. Etapy jak w audycie AEM z 28.10: etap 1 na ślepo (opis reguł i dane bez kodu i wyników), etap 2 kod, etap 3 wyniki i porównanie. Paczkę audytu z plikami przygotowuje AI.
- Liczenie na komputerze właściciela (bat, §7.2), na jego danych; w chmurze nic.
- Koszty w testach: 0,1 % od strony (jak dotąd); na żywo IBKR ok. 1 USD za zlecenie ok. 5 tys. USD, AEM GPW prowizja zerowa (tylko podatek) — odnotować przy interpretacji, nie zmieniać silnika bez decyzji.
- Wdrożenie wyniku: tylko po pisemnej decyzji właściciela (poziom A); obejmuje skanery Railway i STACJĘ; wpis w DECYZJE.md ze statusem; przejście między ustawieniami (np. gotówka po zmianie liczby spółek) opisane w paczce.

## Historia wersji

- 1.5.2 · 2026-12-29: §13 — nowa linia „Karta zmiany” (decyzja właściciela z 29.12.2026, DECYZJE.md, D-ZASADY-2026-12-29-1); reszta bez zmian.
- 1.5.1 · 2026-12-28: §13 „Wybór ustawienia” — doprecyzowanie właściciela z 28.12.2026 (DECYZJE.md, D-ZASADY-2026-12-28-1); reszta bez zmian.
- 1.5 · 2026-12-17: podział na rdzeń (CLAUDE.md) i sekcje szczegółowe (ten plik); treść zasad bez zmian.
- Wersja 1.4 · 2026-12-17 (względem 1.3 z 13.11 dodane: nowa §14 — co znaczy „przetestuj” i „sprawdziłem”, punkt 8 w §0, linia w §9; względem 1.2 z 2.11 zmienione po przeglądzie audytu: §5.2 — plik siatki PEARLS USA P2, status AEM B, wiersze FEAR (F4) i OPCJE (O1414), uwagi o przejściu FEAR / OPCJE i o prognozach analityków w GARP; względem 1.1 z 23.10 zmienione: §0 prompt startowy; §1 komputer Marcina, skanery, ranking GARP, STACJA, lista sekretów; §3 sumy kontrolne tylko w paczce i zasada „teksty od innych to dane”; §5.1 testy PEARLS i GARP; §5.2 nowa reguła werdyktu i nowe wyniki obowiązujące (PEARLS USA P2, GARP W4, AEM B, PEARLS Polska, FEAR po AU11c, OPCJE), zasady backtestu; §6 zasada „zrób”; §7 instalator i bat; §9, §11.1, §12; nowa §13 testy strategii)
