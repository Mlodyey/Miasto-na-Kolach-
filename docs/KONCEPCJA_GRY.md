# Miasto na kołach — koncepcja gry
Wersja robocza 0.1 — 12 grudnia 2026. Dokument projektowy, nie opis gotowych funkcji.

## Wizja
Otwarty survival postapokaliptyczny bez obowiązkowego finału. Skażone powietrze wymusza życie w szczelnych bunkrach i pojazdach. Eksploracja, odzysk materiałów, własne konstrukcje, logistyka i rozwój bazy są ważniejsze niż walka. Gracz może zostać nomadą, mechanikiem, handlarzem lub budowniczym. Prosta obsługa, głęboka fizyka; nie symulujemy każdej czynności ręcznej.

## Pętla gry
Start w małym prywatnym bunkrze. Wyprawy piesze z plecakiem i ograniczonym czasem przebywania na zewnątrz (roboczo do 6 godzin dziennie, do wyważenia). Maski, filtry, burze toksyczne, żywność, energia i wentylacja. Odzysk części, rozbudowa warsztatu, pierwszy wózek, pierwszy pojazd, dalsze wyprawy i coraz większe konstrukcje. Brak obowiązkowego celu w postaci krainy z czystym powietrzem.

## Odzysk
Każdy obiekt ma określony skład materiałowy. Wraki dają standardowe blachy i profile oraz osobno funkcjonalne podzespoły (koła, osie, silniki, skrzynie, akumulatory). Ruiny dają cegły, pustaki, drewno, drzwi, okna, rury i przewody. Nie wycinamy dowolnych kształtów z modeli w pierwszej wersji. Zasoby ograniczone masą i możliwościami transportu; później holowanie, lawety, dźwigi i przewóz całych wraków. Materiały mają wiele zastosowań.
Roboczy katalog: blachy 0,5×0,5 m, 1×0,5 m, 1×1 m; grubości 2, 5, 10 mm; profile 0,5, 1 i 2 m; trzy klasy kół, osi i silników, dwie skrzynie, trzy pojemności zbiorników. Dokładne parametry do testów.

## Uniwersalny konstruktor
Jedna swobodna kamera 3D, sterowanie dotykowe. Siatka robocza 5 cm, rozszerzana według potrzeb, widoczna na aktywnej płaszczyźnie; początkowy obszar roboczo 4×4×4 m. Przyciąganie do powierzchni i kompatybilnych punktów; zielony podgląd poprawnego montażu, czerwony kolizji lub braku połączenia. Obrót w trzech osiach początkowo co 90°, później opcjonalnie 45°. Dowolne konstrukcje z katalogu, bez obowiązkowych receptur. Możliwość przesuwania, odłączania i ponownego montażu.
Połączenie automatyczne po zatwierdzeniu, bez spawania, śrub i nitów na pierwszym etapie. W danych zapisujemy połączone elementy, miejsce i wytrzymałość połączenia. Montaż nie gwarantuje funkcjonalności. Ten sam system dla pojazdów, przyczep, bunkrów i maszyn. W świecie ograniczeniem może być rozmiar warsztatu.

## Fizyka i stan techniczny
Rozdzielić konstrukcję od symulacji ruchu: sztywna bryła ramy z osprzętem, osobno koła, zawieszenie i napęd. Masa z wymiarów i gęstości, środek ciężkości, obciążenie osi, stabilność, przyczepność, moment obrotowy, przełożenia, opory i spalanie. Napęd wymaga poprawnej drogi przekazania momentu: silnik, skrzynia, wał, oś/dyferencjał, koła (szczegóły do testów).
Materiały mają odporność na zginanie, ściskanie i rozciąganie, zależną od przekroju i stanu. Połączenia również mają wytrzymałość. Podgląd obciążenia zielony/żółty/czerwony. Początkowo uproszczone uszkodzenia procentowe i odrywanie elementów po przekroczeniu granicy, bez deformacji siatki. Model przybliżony, nie obliczenia certyfikacyjne.
Stan techniczny 0–100%: w uproszczonym modelu silnik 100 KM w stanie 30% daje 30 KM; zużyte opony tracą przyczepność, rama nośność, akumulator pojemność. To reguły gry, nie uniwersalne zależności rzeczywiste. Później hierarchiczna budowa podzespołów, osobny tryb mechanika, wymiana części, remonty i ulepszenia.
Przepychanie przeszkód zależy od siły napędowej, przyczepności i nacisku na osie; zderzenia od masy, prędkości, geometrii i wytrzymałości. Pług z blachy i profili może usuwać przeszkody; mocowania i rama również podlegają obciążeniom. Grubość i masa mają konsekwencje.

## Bunkier i świat
Rozbudowa pomieszczeń z odzyskanych materiałów, szczelność, izolacja, śluzy, wentylacja, magazyn, warsztat, uprawa żywności. Akumulatory i generatory mogą zasilać bazę i pojazdy. Możliwe tryby: świat/podróż, postać poza pojazdem, konstruktor, później zarządzanie osadą. Nieprzewidywalne znaleziska, burze, niebezpieczne autonomiczne maszyny i roboty (później). Walka opcjonalna, nie główny cel.

## Rozwój społeczny (później)
Najpierw mechaniki jednoosobowe. Potem wspólne podziemne miasto, handel, warsztaty, produkcja, wynajem, konwoje, pomoc drogowa i radio. Współpraca z praktycznych potrzeb, nie przymus. Prywatna baza chroniona podczas nieobecności; unikać destrukcyjnego PvP. Śmierć nie kończy gry; roboczo odrodzenie w bazie i możliwość odzyskania porzuconego pojazdu.

## Kolejność realizacji
1. Poligon: płaski plac, nieograniczony katalog, konstruktor 3D, automatyczne połączenia, zapis projektu, tryby budowania i testu.
2. Wózek bez napędu: masa, koła, stabilność, obciążenie i holowanie.
3. Pojazd silnikowy: napęd, kierowanie, paliwo, przyczepność, uszkodzenia.
4. Bunkier, postać, ekwipunek, odzysk, podstawowe przetrwanie.
5. Połączenie pętli eksploracja–odzysk–budowa–wyprawa.
6. Rozbudowa świata, mechanika szczegółowa, gospodarka i multiplayer.
Technologia docelowo przeglądarkowa, JavaScript/TypeScript, priorytet płynności na telefonie (Safari). Dobór silnika fizycznego i dokładne parametry wymagają prototypowania.
