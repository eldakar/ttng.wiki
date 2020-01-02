# Odczyt
`/f lub findme` - sprobuje znalesc lokacje, na ktorej sie znajdujemy. Komenda ta jest automatycznie wykonywana przy wysiadaniu ze srodkow transportu, lub innych specyficznych rzeczy...

`/reconnect` - probuje nawiazac polaczenie z zewnetrzna mapa

# Zapis 
## Poziom 1

### Pochodnie
`/r` - koloruje aktualny pokoj na czerwono

`/y` - koloruje aktualny  pokoj na zolto

`/c` - resetuje kolorowanie `/r` i `/y` globalnie

### Notatki i komendy
`/n <string>` - dodaje notke w aktualnym pokoju. Notki wyswietlaja sie chronologicznie, w oknie mapy

`/nc (F1|F2|F3) <komendy>` - odmiana komendy /event, pozwalajaca na krotkotrwale (resetuje sie po wyjsciu lub uzyciu) ustawienie klawisza funkcyjnego. Komendy te zapisuja sie globalnie.
Dobrym przykladem, moga byc specjalne przejscia, pulapki lub karczmy, gdzie oczekiwane jest wpisanie wiecej niz jednej komendy za jednym razem. **UWAGA! - komendy nalezy rozdzielic przecinkiem, bez spacji.**

`/s` - wyswietla wszystkie notki w obrebie 100 krokow, dookola aktualnej lokacji.

`/s <string>` - wyswietla wszystkie notki zawierajace slowo **string**, w obrebie 100 krokow, dookola aktualnej lokacji, 

`idz[liczba]` - lista zwrocona przez komendy `/s` i `/s <string>` uaktualnia aliasy lazika, ktorych mozna uzyc, w celu dotarcia na dana lokacje (kurwa)

`/event <string>` - dodaje komende `_lokacyjna_` w aktualnym pokoju - _DEPRECATED_

`/command <string>` - dodaje komende w aktualnym pokoju, ktora wykona sie po wejsciu do niego (Dobry przyklad to expowiska, przy ktorych wejsciu, mozna ustawic sortowanie celow).


```
komenda idz ustala predkosc lazika, zaleznie od dystansu:
ruch co 2 sekundy, dla lokacji oddalonej o 50 lub wiecej krokow
ruch co 1 sekunde, dla lokacji oddalonych od 10 do 50 krokow
ruch co 0.5 sekundy, dla lokacji oddalonych nie wiecej niz 10 krokow
```

### Kolorowanie
`/mark as <terrain>` - oznacza dana lokacje jako **terrain**. Niektore z wartosci, maja dodatkowe wlasciwosci.
```
post - poczta, kolor
food - karczma, kolor, **event** na siadanie/ wybieranie siedzenia
water - fontanna, kolor, **event** na picie do syta
vendor - sklep, kolor, terrain
checkpoint - drogowskaz _DEPRECATED_, kolor


