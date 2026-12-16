# Miasto na kołach — koncepcja gry
Wersja robocza 0.9 — 12 grudnia 2026. Dokument projektowy, nie opis gotowych funkcji.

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

## Zagrożenie technologiczne i kontrola świata (ustalenia 12 grudnia 2026)
- Autonomiczna AI kontroluje powierzchnię. Skażenie i patrole uzasadniają start pod ziemią; później możliwe bezpieczne bazy naziemne i mobilne miasta.
- Typy maszyn rozwijane etapami: drony zwiadowcze, mechaniczne psy, androidy, ciężkie roboty i autonomiczne pojazdy. Odzysk elektroniki, czujników, silników i akumulatorów. Drony w widoku izometrycznym mają widoczne śmigła, wysokość i cień.
- Każdy gracz od początku ma minimapę z podstawowym wykrywaniem zagrożeń. Radary pojazdów, budynków i własnych dronów zwiększają zasięg oraz umożliwiają oddalenie minimapy i współdzielenie danych. Własne drony zwiadowcze ograniczone energią i łącznością. Zasięgi do wyważenia.
- Świat dzielimy na niewidoczne sektory: naturalne zagęszczenie maszyn, regionalny poziom zainteresowania działalnością graczy oraz docelowo niezależny poziom kontroli terenu. Więcej maszyn w rejonach miejskich i przemysłowych; wartościowe budynki mają silniejszą ochronę.
- Eskalacja od zwykłych patroli przez dodatkowy zwiad i aktywne poszukiwania do ataków na bazę i ciężkich jednostek. Liczba poziomów nie jest zamknięta. Zagrożenie może spadać po ograniczeniu aktywności; przenosiny pozwalają opuścić niebezpieczny sektor.
- Początkowo patrole generowane losowo poza polem widzenia, zgodnie z lokalizacją, wartością obiektów i poziomem zagrożenia. Bez budowania rzeczywistych baz, fabryk i gospodarki maszyn na tym etapie. Pełna symulacja przeciwnika to opcja późniejsza.
- Multiplayer: gracze mogą łączyć bunkry i tworzyć wspólne miasta, dzielić zadania (konstrukcja, energetyka, odzysk, obrona), budować sieci radarowe i wieżyczki oraz wspólnie patrolować teren. Duże miasto może zwiększać zainteresowanie maszyn, a jednocześnie utrzymywać bezpieczną strefę dzięki obronie. Kontrola sektora nie oznacza automatycznego wyzerowania zagrożenia.
- Docelowo bezpieczne szlaki między miastami, konwoje i handel. Już przy projektowaniu sektorów przewidzieć kontrolę przez gracza lub społeczność, lecz wdrożenie miast i multiplayera pozostawić na później.

## Kondygnacje, widok pełnoekranowy i adaptacja ruin
- Dwa przełączalne tryby prezentacji całego świata: widok rzeczywisty 3D (domy, ruiny, pojazdy i mapa w pełnej bryle, z dachami i wszystkimi kondygnacjami, naturalne zasłanianie obiektów) oraz widok kondygnacji (przekrój warstwowy z wyborem piętra). Przełącznik dostępny w świecie i konstruktorze; zmiana widoku nie zmienia położenia postaci ani stanu konstrukcji. W trybie rzeczywistym kamera pozostaje pod kątem izometrycznym i umożliwia oglądanie całych obiektów bez automatycznego odsłaniania pięter.
- Wspólny system kondygnacji we wszystkich trybach świata i konstruktora, dla budynków, bunkrów i pojazdów. Przyciski +/−, wskaźnik poziomu: 0 powierzchnia, ujemne pod ziemią, dodatnie powyżej; dla pojazdów poziomy względem ich własnej podstawy. Numer kondygnacji i rzeczywista wysokość to odrębne dane.
- Przełączanie oglądanej kondygnacji nie przenosi postaci; fizyczne przejście wymaga schodów, drabiny lub windy. Brak sztywnego projektowego limitu pięter; ograniczenia wynikają z materiałów, fundamentów, nośności, a w pojazdach także stabilności i obciążenia ramy. Limity techniczne do prototypowania.
- Widok warstwowy: wyższe kondygnacje i dach ukrywane podczas oglądania wnętrza wybranego piętra. Półprzezroczysty obrys sąsiedniej kondygnacji, zwłaszcza ścian, słupów i belek poniżej przy nadbudowie, pozwala zachować ciągłość podpór.
- Tryb pełnoekranowego rzutu kondygnacji: kamera z góry pod kątem izometrycznym, dopasowanie kadru do całej powierzchni wybranego piętra (również w wielopiętrowym pojeździe), bez zasłaniania przez wyższe poziomy. Roboczo opcja przybliżania i przesuwania oraz powrotu do zwykłego widoku 3D. Na telefonie maksymalizacja obszaru roboczego w obrębie dostępnego ekranu.
- Ruiny można rozbierać, naprawiać, rozbudowywać i adaptować na bazę, również naziemną, jeśli zapewniono ochronę przed skażeniem i maszynami. Zamykane drzwi z kluczem blokują normalne wejście nieuprawnionym graczom; później klucze dla współpracowników i uprawnienia miasta. Zasady włamań, przejmowania budynków i ochrony przed destrukcyjnym PvP pozostają do ustalenia.

## Uproszczona wytrzymałość — decyzja dla MVP
Ta sekcja zastępuje wcześniejsze założenia o szczegółowej analizie sił na pierwszym etapie. Zginanie, ściskanie, rozciąganie, rozkład naprężeń, szczegółowe obciążenia połączeń i podpór oraz wizualizacja naprężeń są odłożone na później. Zachować dane geometrii, materiałów i połączeń, aby umożliwić rozbudowę.
- Element ma materiał, wymiary, grubość, masę (z objętości i gęstości), maksymalną wytrzymałość w punktach gry oraz stan techniczny 0–100%. Uszkodzenia zmniejszają pozostałą wytrzymałość; przy zerze element jest zniszczony.
- Robocze wartości odniesienia dla grubości 10 mm: stal 1000 punktów, drewno 300 punktów. Automatyczne skalowanie grubością. Proponowany prosty wariant liniowy: HP_max = HP_10mm × grubość_mm / 10; przy 1 mm stal 100, drewno 30. Alternatywne skalowanie nieliniowe do ustalenia: podane w rozmowie przykłady 10 i około 1 punktu przy 1 mm nie wynikają z proporcji liniowej. Nie traktować punktów jako jednostek inżynieryjnych. Wpływ powierzchni i kształtu na HP do późniejszego wyważenia.
- Zachować podstawową fizykę pojazdu: masa, nośność osi, moc silnika, przyczepność, spalanie i uproszczone uszkodzenia. Bez pełnego solvera konstrukcyjnego w MVP; proste reguły podparcia i montażu zamiast analizy naprężeń.

## Scalanie materiałów i profili w konstruktorze
- W MVP scalać elementy tego samego materiału, typu i identycznych wymiarów bazowych (dla płyt zgodny obrys). Nakładanie płyt na siebie zwiększa grubość: 1 + 1 mm = 2 mm; kolejne warstwy można dodawać. Analogicznie deski. Masa sumuje się, wytrzymałość maksymalna jest przeliczana według przyjętej uproszczonej reguły grubości. Scalanie nie naprawia automatycznie uszkodzeń.
- Profile stalowe o zgodnym przekroju i długości można scalać bokiem (zwiększenie szerokości zespołu) lub jeden nad drugim (zwiększenie wysokości zespołu). Przykład: dwa profile 40 × 40 mm dają zespół o obrysie 80 × 40 albo 40 × 80 mm. Nie oznacza to litego przekroju ani zwiększenia grubości ścianek; masa jest sumą składowych. W MVP wytrzymałość zespołu profili to suma punktów składowych, bez obliczeń kierunkowych; zachować geometrię i położenie składowych na przyszłość.
- Proponowany interfejs: dosunięcie zgodnych powierzchni, podgląd wyniku i zatwierdzenie scalenia. Różne materiały, nieregularne obrysy i szczegółowa mechanika połączeń później.

## Panel techniczny elementu
- Na komputerze najechanie kursorem, na telefonie pojedyncze dotknięcie elementu pokazuje jego parametry. Sam podgląd nie przesuwa ani nie modyfikuje elementu.
- Panel: nazwa, materiał, długość, szerokość, wysokość, grubość (dla profili grubość ścianki), masa, maksymalna i pozostała wytrzymałość w punktach, stan techniczny w procentach. Dla zespołów również liczba składowych; dane aktualizowane po zmianie wymiarów, scaleniu lub uszkodzeniu.
- Przy scalaniu identycznych elementów pokazać wybór: zwiększ grubość (warstwy), zwiększ powierzchnię (wzdłuż lub w poprzek), a dla profili odpowiedni kierunek zwiększenia obrysu. Podgląd parametrów wyniku przed zatwierdzeniem. Szczegółowe reguły dopasowania zależne od geometrii.

## Materiały, obróbka i narzędzia — MVP
- Zastąpić wcześniejszy katalog profili czterema prostymi elementami: pełna prostokątna sztabka stalowa, kantówka drewniana, blacha stalowa i płyta drewniana. Bazowa długość sztabki 25 cm, bazowy obrys płyt 25 × 25 cm. Pozostałe wymiary do wyważenia. Bez rur i okrągłych elementów na początku.
- Te same materiały służą do konstrukcji i receptur. Można je docinać, skracać i scalać; pozostałości zachowują wymiary i masę, wracają do ekwipunku. Receptury sprawdzają materiał i wymagane wymiary, zużywają składniki i tworzą gotowy przedmiot gry.
- Przykładowa umowna receptura kilofa: dwie sztabki stalowe po 25 cm oraz kantówka drewniana długości 1 m. Pozostałe narzędzia początkowe: łom, młotek, łopata, siekiera; receptury do wyważenia. Narzędzia mają stan i skuteczność zależną od zastosowania. Broń palna odłożona.
- Poligon z nieograniczonym katalogiem czterech elementów; boczny przewijany ekwipunek w siatce ze stronami. Dotknięcie zaznacza i podświetla element, pokazuje parametry i umożliwia przenoszenie, obrót, montaż lub odłożenie.
- Reguły montażu: sztabki i kantówki tworzą ramę, płyty poszycie i podłogi. Docelowo silnik mocowany do odpowiedniej ramy, wyposażenie mieszkalne wymaga odpowiedniej powierzchni, akumulator podstawy lub mocowania. Każdy przedmiot ma dopuszczalne typy montażu.

## Wymiary bazowe i gotowe projekty pojazdów
- Zatwierdzone elementy początkowe: pełna sztabka stalowa i kantówka drewniana 4 × 4 × 25 cm; blacha stalowa 25 × 25 cm, grubość 1 mm; płyta drewniana 25 × 25 cm, grubość 10 mm.
- Obok swobodnego konstruktora dostępny katalog gotowych receptur/projektów pojazdów. Gracz wybiera projekt, widzi wymagane materiały i podzespoły oraz braki w ekwipunku; po spełnieniu wymagań może zbudować pojazd bez ręcznego rozmieszczania elementów.
- Proponowane pierwsze projekty: wózek ręczny, prosty pojazd silnikowy, mały pojazd mieszkalny (kolejne etapy rozwoju). Gotowy pojazd korzysta z tych samych danych części i połączeń co konstrukcja ręczna, można go później rozbudowywać i naprawiać w konstruktorze. Koszty receptur wynikają z listy części, bez darmowego generowania materiałów. Dokładne projekty i koszty do ustalenia podczas prototypowania.

## Kolejność realizacji
1. Poligon: płaski plac, nieograniczony katalog, konstruktor 3D, automatyczne połączenia, zapis projektu, tryby budowania i testu.
2. Wózek bez napędu: masa, koła, stabilność, obciążenie i holowanie.
3. Pojazd silnikowy: napęd, kierowanie, paliwo, przyczepność, uszkodzenia.
4. Bunkier, postać, ekwipunek, odzysk, podstawowe przetrwanie.
5. Połączenie pętli eksploracja–odzysk–budowa–wyprawa.
6. Rozbudowa świata, mechanika szczegółowa, gospodarka i multiplayer.
Technologia docelowo przeglądarkowa, JavaScript/TypeScript, priorytet płynności na telefonie (Safari). Dobór silnika fizycznego i dokładne parametry wymagają prototypowania.

## Anira i stacja kosmiczna — ustalenia 16 grudnia 2026
- Anira jest postacią wspierającą graczy z cywilnej stacji kosmicznej na orbicie Ziemi. Obserwuje sytuację, przekazuje komunikaty, ostrzeżenia o skażeniu i maszynach, informacje o zasobach oraz zadania. Docelowo możliwe dynamiczne reakcje AI na stan świata i działania graczy.
- Awatar: prywatny awatar HeyGen „Anira”, wybrany cywilny wygląd (drugi wariant), ID 248446aed0b741350e817027cca4c1e8. Wybrany głos Cassidy – Expressive & Imaginative, ID 95d52e056b7b495dab8f090b44fa2ec4; dialogi po polsku, wymowa do sprawdzenia. Pierwsza próbka wideo: ff2c7f307394123005740311e9842f77. Planowana sceneria kolejnych transmisji: wnętrze stacji, widok Ziemi za oknem.
- Wątek ratowania stacji ujawnia się dopiero po osiągnięciu odpowiednio wysokiego poziomu rozwoju technologicznego, nie po ustalonej liczbie godzin czy dni. Każdy gracz lub społeczność rozwija się we własnym tempie. Przykładowe warunki: rozwinięta baza, energetyka, warsztat i zaplecze przemysłowe; konkretne progi do ustalenia.
- Proponowany zwrot: stacja traci możliwość utrzymania orbity i Anira potrzebuje pomocy. Gracze rozwijają technologie kosmiczne i mogą zbudować pojazd zdolny dotrzeć do stacji. Misja stanowi późny etap rozwoju, nie obowiązkowy finał gry. Szczegóły awarii i realizacji do ustalenia.
- Powyższe to koncepcja fabularna, nie wdrożone mechaniki.
