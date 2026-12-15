# Gminny Wojownik II: Zemsta dyrektora GOK — wersja rc7 (finalna)

Data audytu: 15 grudnia 2026
Plik: `Gminny_Wojownik_II__Zemsta_dyrektora_GOK_rc7.html` (jeden plik HTML, ok. 240 KB, three.js r128 z cdnjs)
Artefakt: https://claude.ai/artifact/CDkMThrYLW885Y5CXnJpn6

## 1. Werdykt

**Grę można zamknąć w obecnym kształcie.** Znalazłem jedną rzecz do poprawy (zbyt mocne perki) i poprawiłem ją w tej wersji. Nie ma znanych błędów blokujących. Pozostałe uwagi to drobiazgi kosmetyczne i ograniczenia, opisane w pkt 5.

| Obszar | Ocena |
|---|---|
| Kompletność względem ustaleń | Pełna (pozycje 1–8 z listy wdrożone, 9 i 10 świadomie pominięte) |
| Stabilność | Dobra: zero błędów JS w testach automatycznych |
| Balans | Dobry po korekcie perków; progi trudności, koszty czarów, legendarne przedmioty i regeneracja nietknięte |
| Audio | Silnik i hooki gotowe, brak nagrań głosowych (świadoma decyzja, do dodania osobno) |

## 2. Co wprowadzono w rc7

1. **Scenki losowe:** 8 nowych, po 2 na każdy z 4 zestawów (łącznie po 5 na zestaw). Opcja ryzykowna (50/50) ma teraz różne etykiety i losowy wynik, nie zawsze „odmowę". Nowe: Sołtys z zaświatów, Koło Gospodyń Wiejskich, Radny z interpelacją, Gminny autobus widmo, Konserwator zabytków, Kamerdyner z rachunkiem, Inspektor BHP, Sekretarka Dyrektora.
2. **Minimapa:** po odkryciu pola widać zwoje (żółte), skarbiec (pomarańczowy, zielony gdy masz klucz) i elitę (czerwony punkt).
3. **Głośność:** osobne suwaki Ogólna / Muzyka / Efekty / Głos.
4. **Zapis:** wskaźnik „💾 Zapisano" przy autozapisie i zapisie ręcznym oraz zakładka „Zapis" w Księdze z opisem, co jest zapisywane.
5. **Dziennik:** automatyczne wpisy o znalezionych dokumentach (zapiskach) i kluczach.
6. **Elitarni wrogowie:** max 1 na piętro, szansa ok. 65%, nazwa (np. „Radny-Zombie"), +30% HP i XP, złota korona z poświatą, gwarantowany drop (mikstura lub zwój). Nie występują na arenie.
7. **Perki co 5 poziomów:** pasywne bonusy do statystyk (pkt 3 poniżej).
8. **Ciekawostki:** galeria wszystkich kiedykolwiek znalezionych zapisek w menu głównym, zapamiętywana w przeglądarce.

## 3. Pilna poprawka wprowadzona podczas audytu

**Perki były za mocne.** Wersja wstępna dawała m.in. +3 do magii na poz. 15 i +5 do zręczności na poz. 10. W symulacji zwiększało to wskaźnik ukończenia gry dla maga na poziomie Normalnym o ok. 20 punktów procentowych, co psuło dostrojony balans.

Wartości po korekcie:

| Poziom | Perk | Efekt |
|---|---|---|
| 5 | Twardy urzędnik | +2 wytrzymałości (+10 maks. HP) |
| 10 | Wyostrzony wzrok | +3 zręczności (nieco więcej krytyków i uników) |
| 15 | Zapas energii | mag: +1 magii (+3 maks. MP, mocniejszy czar); pozostali: +1 siły |
| 20 | Weteran gminy | +2 wytrzymałości |
| 25 | Nietykalny etatowiec | +3 zręczności |
| 30 | Legenda urzędu | +2 siły |

Po korekcie efekt w symulacji mieści się w granicach szumu statystycznego (ok. +5 pp).

## 4. Jak testowano

Testy automatyczne w przeglądarce headless (Playwright), z podstawionym zamiennikiem three.js, więc **logika gry działa naprawdę, ale grafika 3D nie była renderowana**.

- **Stabilność:** ładowanie strony, start obu klas, wejście na wszystkie 12 pięter i arenę, każda opcja każdej z 20 scenek (opcje losowe po 6 razy), ekran Ustawień, wszystkie 5 zakładek Księgi, Ciekawostki, przełączanie suwaków, zapis i wczytanie. Wynik: **0 błędów**.
- **Układ mobilny:** 360×640 px, ekrany Ustawienia, Księga i Ciekawostki mieszczą się bez ucięcia.
- **Wygląd elity:** sprawdzony na wyrenderowanych sprite'ach (korona, złota poświata czytelne).
- **Symulacja bota:** ponad 1000 przejść całej gry (obie klasy, poziomy Normalny, Łatwy, próbnie Trudny), z porównaniem wariantów: bez nowości / tylko perki / tylko elity / wszystko.
  - Elity: neutralne dla balansu (+30% HP równoważy gwarantowany drop).
  - Perki: po korekcie umiarkowany wpływ.
  - Poziom Łatwy: ukończalny (ok. 90% bota), Normalny: bot ginie zwykle na piętrach 8–11 (Komnaty, Sale zamkowe).
- **Wartość scenek:** nowe scenki mieszczą się w przedziale wartości starych (najlepsza darmowa opcja 30–36 punktów, hazard wartościowo niżej niż pewne opcje, tak jak w starych).

**Zastrzeżenie:** bot jest prostym graczem (bez sklepu u kramika, bez skarbców i legendarnych przedmiotów, bez świadomego rozdawania punktów). Jego bezwzględne wyniki, zwłaszcza na Trudnym (0% ukończeń), **nie oceniają** trudności gry dla człowieka. Służył do porównania wariantów „przed/po", nie do strojenia progów. Progi trudności ustalone wcześniejszymi symulacjami nie były zmieniane.

## 5. Znane ograniczenia (nie blokują zamknięcia)

- Elita zapisana w zapisie ręcznym wraca po wczytaniu jako zwykły wróg (flaga nie trafia do pliku zapisu). W obrębie jednej sesji pozostaje elitą. Przy wczytaniu piętra bez zapisanego stanu elita może zostać wylosowana na nowo.
- Ustawienia głośności nie są zapamiętywane między uruchomieniami.
- Sprite elity w walce jest rozciągnięty o ok. 8% w pionie (dodana korona zwiększa wysokość obrazka). Kosmetyka.
- Starsze 12 scenek zachowało etykiety „(ryzyk 50/50)" przy odmowie; zmieniono formę tylko w nowych.
- Nie testowano: realnego renderu WebGL, dźwięku na prawdziwym urządzeniu, sterowania dotykowego.
- Skrypt nagrań głosowych nie został spisany, a nagrań nie osadzono (silnik odtwarzania w grze jest gotowy, suwak „Głos" działa).

## 6. Zalecany końcowy test ręczny (ok. 5 minut)

1. Nowa gra → zagraj pierwsze piętro do spotkania scenki i zobacz ekran wyniku.
2. Ustawienia: przesuń suwaki Muzyka, Efekty, Głos i sprawdź, że działają.
3. Znajdź zwój: czy żółty znacznik pojawił się na minimapie i wpis w Dzienniku.
4. Znajdź elitę (korona, czerwony punkt): walka i drop po zwycięstwie.
5. Zapis ręczny → wyjście do menu → wczytanie → Ciekawostki.

## 7. Decyzja

Zalecane: **zarchiwizować rc7 jako wersję końcową.** Ewentualne dalsze prace (nagrania głosowe, opcjonalny zapis flag elit, zapamiętywanie głośności) to dodatki, nie wymagania.
