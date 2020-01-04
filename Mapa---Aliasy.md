# Odczyt
`/f lub findme` - sprobuje znalesc lokacje, na ktorej sie znajdujemy. Komenda ta jest automatycznie wykonywana przy wysiadaniu ze srodkow transportu, lub innych specyficznych rzeczy...

`/reconnect` - probuje nawiazac polaczenie z zewnetrzna mapa

`pidz` - lazik

# Zapis 
## Poziom #1
Poziom ten jest podstawowym poziomem do prawidlowego funkcjonowania mapy. Cumowanie okretow, pisanie notek i ustawianie komend na lokacjach.

### Discover
`/disc` - komenda wykonuje dla nas pare waznych czynnosci
> * Dodaje GMCP, short i dostepne wyjscia danej lokacji do mapy - umozliwiajac wyszukiwarce lokacji znalezienie naszej pozycji
> * Probuje okreslic, na jakim typie lokacji sie znajdujemy, ustawiajac odpowiednio `/mark` - opisany nizej.
> * Sprawdza, czy brakuje nam jakis wyjsc

**UWAGA!! Zanim uzyjesz tej komendy, upewnij sie ze jestes w prawidlowym pokoju na mapie!!!**

### Pochodnie
`/r` - koloruje aktualny pokoj na czerwono

`/y` - koloruje aktualny  pokoj na zolto

`/c` - resetuje kolorowanie `/r` i `/y` globalnie

### Notki i komendy lokacyjne
`/n <string>` - dodaje notke w aktualnym pokoju. Notki wyswietlaja sie chronologicznie, w oknie mapy

`/nc (F1|F2|F3) <komendy>` - odmiana komendy /event, pozwalajaca na krotkotrwale (resetuje sie po wyjsciu lub uzyciu) ustawienie klawisza funkcyjnego. Komendy te zapisuja sie globalnie.
Dobrym przykladem, moga byc specjalne przejscia, pulapki lub karczmy, gdzie oczekiwane jest wpisanie wiecej niz jednej komendy za jednym razem. **UWAGA! - komendy nalezy rozdzielic przecinkiem, bez spacji.**

`/s` - wyswietla wszystkie notki w obrebie 100 krokow, dookola aktualnej lokacji.

`/s <string>` - wyswietla wszystkie notki zawierajace slowo **string**, w obrebie 100 krokow, dookola aktualnej lokacji, 

`idz[liczba]` - lista zwrocona przez komendy `/s` i `/s <string>` uaktualnia aliasy lazika, ktorych mozna uzyc, w celu dotarcia na dana lokacje (kurwa)
```
komenda idz ustala predkosc lazika, zaleznie od dystansu:
ruch co 2 sekundy, dla lokacji oddalonej o 50 lub wiecej krokow
ruch co 1 sekunde, dla lokacji oddalonych od 10 do 50 krokow
ruch co 0.5 sekundy, dla lokacji oddalonych nie wiecej niz 10 krokow
```

`/event <string>` - dodaje komende `_lokacyjna_` w aktualnym pokoju - _DEPRECATED_

`/command <string>` - dodaje komende w aktualnym pokoju, ktora wykona sie po wejsciu do niego (Dobry przyklad to expowiska, przy ktorych wejsciu, mozna ustawic sortowanie celow).

### Kolorowanie
`/mark as <terrain>` - oznacza dana lokacje jako **terrain**. Niektore z wartosci, maja dodatkowe wlasciwosci.
```
post - poczta, kolor
food - karczma, kolor, **event** na siadanie/ wybieranie siedzenia
water - fontanna, kolor, **event** na picie do syta
vendor - sklep, kolor, terrain
checkpoint - drogowskaz _DEPRECATED_, kolor
bank - bank, kolor, **event** denominuj
danger - kolor, terrain
knowledge - wiedza, **event** TODO
training - gp, kolor
smith - kowal, kolor, **event** w_kuzni
storage - skrzynie, kolor
port - port, kolor, terrain
herb - zielarz, kolor, **event** kup wszystkie ziola TODO
forest - las, kolor, terrain
field - laka, kolor, terrain
beach - plaza, kolor, terrain
river - rzeka, morze, kolor, terrain
lake - jezioro, kolor, terrain
bush - gaszcz, kolor, terrain
swamp - bagno, kolor, terrain
lava - u ryboludzi, kolor, terrain :)
mountain - gory, kolor, terrain
desert - pustynie, kolor, terrain
road - droga, kolor, terrain > WYJEBAC
graveyard - cmentarz, kolor, terrain
```

## Poziom #2
`/map dig <kierunek>` - tworzy pokoj w danym kierunku
> TinTina nie interesuje, czy dany *kierunek* to kompasowa czy abstrakcyjna wartosc. Kierunki *kompasowe* da sie wyswietlic na mapce, i to jedyna roznica. 
> Mozna spokojnie uzywac komendy tak: `/map dig karczma` co pozowli nam przenosic sie na mapie, po wpisaniu karczma.

`/map del <kierunek>` - usuwa pokoj w danym kierunku

`/map wyj <kierunek> <komenda>` - dodaje wyjscie specjalne w danym **kierunku**
> Naprzykald `/map wyj e przecisnij sie przez szczeline`

`/map hide <kierunek>` - ukrywa pokoj w danym kierunku
> Jesli wszystkie polaczenia do danego pokoju/pokojow zostaja usuniete, dany sektor mapy zostaje przeniesiony na nowa *karte*. Pozwala to uniknac problemu, gdzie sektory znajdujace sie na tych samych poziomach, pokrywaja sie.

`/map unhide <kierunek>` - odkrywa pokoj w danym kierunku

`/map link <kierunek> <roomid>` - pozwala polaczyc, jednostronnie, z pokojem **roomid** uzywajac *kierunku*

`/map linkb <kierunek> <roomid>` - pozwala polaczyc, dwustronnie, z pokojem **roomid** uzywajac *kierunku*

`/map unlink <kierunek>` - rozlacza z pokojem w **kierunku**, jednostronnie
```
[X]---[ ] 
```
> W powyzszej konfiguracji, stojac na X i wykonujac komende `/map unlink e`, dostaniemy taki rezultat:
```
[X] <-[ ]
```
> Gdzie mozliwe bedzie przejscie z E na W, lecz nie z W na E

`/map unlinkb <kierunek>` - rozlacza z pokojem w **kierunku**, dwustronnie

`/map long <kierunek>` - BUGGED - przedluza polaczenie z pokojem w *kierunku*
```
[X]---[ ]
```
> Po wykonaniu `/map long e` otrzymamy:
```
[X]---------[ ]
```
`/map short <kierunek>` - BUGGED - odwrotnosc `/map long`

`/map void` - ustawia dany pokoj jako pusty/pominiety
```
[ ]---[X]---[ ]
```
> Stojac na X, wykonujac komende `/map void` otrzymamy taki rezultat:
```
[ ]---------[ ]
```
`/map spe <kierunek>` - koloruje polaczenie w *kierunku* na czerwono

