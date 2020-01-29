## Struktura katalogow
Nowe przedmioty mozna dodawac z poziomu githuba. Trzeba byc zalogowanym.

Przedmioty znajduja sie w katalogu [Hihglights/Data](https://github.com/eldakar/ttng/tree/beta/bundles/Highlights/Data).

> Podzielone one sa na kategorie (prosze sie trzymac danej kategori!!).

## Przyklad

1. Chcemy dodac przedmiot `szmaragdowozlota smocza karacena` jako dobrej jakosci, z opisem "Ron Armagh"
2. Otwieramy plik do edycji https://github.com/eldakar/ttng/blob/beta/bundles/Highlights/Data/ekwipunek.tin
3. Znajdujemy odpowiednia sekcje ( w tym przypadku ZBROJE SREDNIE )
4. Kopiujemy (lub nie) jeden z uprzednio wpisanych rekordow (w tym przypadku: 

`#sub {dwuwarstwow%w stalow%w kolczug%w} {<028>%0 <088>( <038>Las Bretonski Szef Zbojow<088> )}; `

5. Podmieniamy czlon po lewej stronie (nazwe) i po prawej (opis).

`#sub {szmaragdowozlot%w smocz%w karacen%w} {<028>%0 <088>( <038>Ron Armagh<088> )};`

> %w na koncu obcietego slowa oznacza, ze chcemy podmieniac dane wyrazenie z odmiana. Nalezy uciac tyle liter, ile moze sie zmienic w odmianie danego slowa. Niezaleznie od ilosci liter, umieszczamy tylko jeden raz %w.

6. W dolnej czesci ekranu wciskamy przycisk **Commit changes**
