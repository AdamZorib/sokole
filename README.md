# Sokole · Falkenwalde

Kronika wsi w gminie Czarne, powiat człuchowski. Wydanie z 20 grudnia 2026 r.

## Czytanie

Po rozpakowaniu otwórz `index.html`. Kronika zawiera 67 pozycji bibliograficznych, 28 ilustracji w czytelni, mapę z punktami i niemieckie streszczenie. Wybierz przypis, żeby przejść do opisu źródła. Przy powiększaniu skanu można sprawdzić, co znajduje się w sąsiednich wierszach.

Osobną opowieść „Dwie drogi wokół stawu” otwiera plik `opowiesc.html`. Prolog, 31 rozdziałów i epilog liczą łącznie około 6030 słów. Przy tempie 180–200 słów na minutę lektura zajmuje 30–34 minuty. To wydanie tekstowe bez nagrania audio.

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
