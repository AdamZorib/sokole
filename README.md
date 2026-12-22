# Sokole · Falkenwalde

Kronika wsi w gminie Czarne, powiat człuchowski. Wydanie z 21 grudnia 2026 r.

## Czytanie

Po rozpakowaniu otwórz `index.html`. Liczba pozycji bibliograficznych wynosi 176. Kronika zawiera reprodukcje w czytelni (36), mapę z punktami i niemieckie streszczenie. Wybierz przypis, żeby przejść do opisu źródła. Przy powiększaniu skanu można sprawdzić, co znajduje się w sąsiednich wierszach.

Osobną opowieść „Dwie drogi wokół stawu” otwiera plik `opowiesc.html`. Prolog, 33 rozdziały i epilog liczą łącznie około 6080 słów. Przy tempie 200 słów na minutę lektura zajmuje 30 min. To wydanie tekstowe bez nagrania audio.

Obie strony, ilustracje i kroje pisma działają lokalnie. Odsyłacze do bibliotek, archiwów i sąsiednich kronik wymagają internetu.

## Publikacja na GitHub Pages

Rozpakuj ZIP. Do głównego katalogu repozytorium `sokole` skopiuj **zawartość** katalogu wydania, łącznie z ukrytym plikiem `.nojekyll`. Plik `index.html` ma leżeć bezpośrednio w katalogu publikacji. Strona działa bez kompilacji. Po włączeniu Pages dla głównego katalogu gałęzi publikacyjnej sprawdź stronę główną, powiększanie mapy i przypis w opowieści.

### Polecenie dla Claude Code

> Przygotuj publikację tej kroniki w repozytorium adamzorib/sokole. Sprawdź bieżący katalog, zdalny adres i lokalne zmiany. Zachowaj pliki niezwiązane z kroniką. Przenieś zawartość rozpakowanego folderu wydania do katalogu głównego repozytorium, zachowując ścieżki względne, podkatalogi i .nojekyll. Uruchom python3 narzedzia/sprawdz.py. Po udanym teście sprawdź różnice, wykonaj commit i wypchnij zmiany. Sprawdź konfigurację Pages oraz działanie obu stron po wdrożeniu.

## Późniejsze poprawki

Edytuj teksty w `index.html` i `opowiesc.html`. Po zmianie faktów sprawdź oba teksty. Kopie redakcyjne `Kronika.md` oraz `Zrodla.csv` powstają z głównej kroniki. Eksport zastępuje te dwie kopie. W katalogu głównym uruchom kolejno

```sh
python3 narzedzia/eksport.py
python3 narzedzia/sprawdz.py
```

Skrypty korzystają ze standardowej biblioteki Pythona 3. Kontrola sprawdza m.in. pliki lokalne, wewnętrzne odsyłacze, spis rozdziałów, ilustracje oraz spójność kopii. Dostępność serwisów zewnętrznych może się zmieniać.

## Źródła i ilustracje

- Okładka w pliku `assets/krajobraz.webp` jest współczesną ilustracją stworzoną z pomocą AI. Inspiracją były układ dróg wokół stawu i położenie mleczarni na historycznej mapie. Woźnica z bańkami na mleko, wygląd budynków i kolory są wyobrażone.
- Obie mapy wykorzystują fragmenty arkusza Hammerstein 2367, Meßtischblatt, w skali 1∶25 000. Pomiar z 1926 roku, wydanie z 1928 roku, poprawki z 1935 roku. Kopia cyfrowa z Archiwum Map WIG, AMPG. Wykaz źródeł zawiera odnośnik do pełnego arkusza.
- Wykaz ujmuje osobno części alfabetyczne indeksu katastru z lat 1772–1773. Dziewiętnaście odnalezionych wpisów nie daje pełnej liczby mieszkańców wsi. Dokumenty dotyczące miejscowości o nazwie Falkenwalde sprawdzaj według powiatu Schlochau, dzisiejszego człuchowskiego.
- Przy skanach zachowaj podpisy, oznaczenia źródeł i informacje o pochodzeniu materiałów. Przed ponownym wykorzystaniem sprawdź warunki właściwe dla danego archiwum. Licencje krojów pisma znajdują się w katalogu `assets`.

## Uzupełnienia z 21 grudnia 2026 r.

Nowe reprodukcje są fragmentami druków. Przypis pod każdą reprodukcją prowadzi do całego dokumentu. Przy relacjach osobistych podano autora i okoliczności powstania. Tropy archiwalne opisane w inwentarzach wymagają sprawdzenia w samych aktach.

- [Klementyna Dominas, Czy warto było… (2), „Gryf” nr 3/1988](https://bibliotekacyfrowa.eu/Content/80/PDF/Gryf%201988%2003%200001.pdf#page=26)
- [Klementyna Dominas, Czy warto było… (3), „Gryf” nr 4/1988](https://bibliotekacyfrowa.eu/Content/81/PDF/gryf8804_001.pdf#page=28)
- [Klementyna Dominas, Czy warto było… (4), „Gryf” nr 5/1988](https://bibliotekacyfrowa.eu/Content/82/PDF/gryf8805_001.pdf#page=28)
- [Klementyna Dominas, Czy warto było… (5), „Gryf” nr 6/1988](https://bibliotekacyfrowa.eu/Content/83/PDF/gryf8806_001.pdf#page=25)
- [Klementyna Dominas, Czy warto było… (6), „Gryf” nr 7/1988](https://bibliotekacyfrowa.eu/Content/84/PDF/gryf8807_001.pdf#page=27)
- [Rozporządzenie Rady Ministrów z 22 VIII 1953 r., Dz.U. nr 41, poz. 194](https://dziennikustaw.gov.pl/D1953041019401.pdf#page=2)
- [Dziennik Urzędowy Województwa Słupskiego, 11 VII 1988 r.](https://bibliotekacyfrowa.eu/Content/434/465.pdf#page=11)
- [Na nudę, „Dziennik Człuchowski”, 10 VIII 2001 r.](https://bibliotekacyfrowa.eu/Content/67604/74107.pdf#page=8)
- [Prezydium Gromadzkiej Rady Narodowej w Sierpowie, 27/769/0](https://www.szukajwarchiwach.gov.pl/en/web/archiwum-panstwowe-w-koszalinie-oddzial-w-slupsku/zespoly?_ZespolyWeb_INSTANCE_zEpUTaJhvA5o_cur=8&_ZespolyWeb_INSTANCE_zEpUTaJhvA5o_delta=100&_ZespolyWeb_INSTANCE_zEpUTaJhvA5o_resetCur=false&p_p_id=ZespolyWeb_INSTANCE_zEpUTaJhvA5o&p_p_lifecycle=0&p_p_mode=view&p_p_state=normal)
- [Stefan Żurawski, „Słupskie Studia Historyczne” 2, 1993, s. 155–162](https://bazhum.muzhp.pl/media/texts/supskie-studia-historyczne/1993-tom-2/slupskie_studia_historyczne-r1993-t2-s155-162.pdf#page=3)
