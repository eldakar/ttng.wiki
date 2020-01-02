# Odczyt
`/f lub findme` - sprobuje znalesc lokacje, na ktorej sie znajdujemy. Komenda ta jest automatycznie wykonywana przy wysiadaniu ze srodkow transportu, lub innych specyficznych rzeczy...

`/reconnect` - probuje nawiazac polaczenie z zewnetrzna mapa

# Zapis 
## Poziom 1

`/event <string>` - dodaje komende `_lokacyjna_` w aktualnym pokoju.

`/command <string>` - dodaje komende w aktualnym pokoju, ktora wykona sie po wejsciu do niego (Dobry przyklad to expowiska, przy ktorych wejsciu, mozna ustawic sortowanie celow).

`/r` - koloruje aktualny pokoj na czerwono

`/y` - koloruje aktualny  pokoj na zolto

`/c` - resetuje kolorowanie `/r` i `/y` globalnie

`/n <string>` - dodaje notke w aktualnym pokoju. Notki wyswietlaja sie chronologicznie, w oknie mapy

`/nc (F1|F2|F3) <komendy>` - odmiana komendy /event, pozwalajaca na krotkotrwale (resetuje sie po wyjsciu lub uzyciu) ustawienie klawisza funkcyjnego. Komendy te zapisuja sie globalnie.
Dobrym przykladem, moga byc specjalne przejscia, pulapki lub karczmy, gdzie oczekiwane jest wpisanie wiecej niz jednej komendy za jednym razem. **UWAGA! - komendy nalezy rozdzielic przecinkiem, bez spacji.**

