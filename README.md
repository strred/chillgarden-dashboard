# Chill Garden – könyvelési műszerfal

Statikus (egyetlen HTML-fájlos) dashboard a Chill Garden könyvelési szerveréhez,
GitHub Pagesen kiszolgálva.

## Szabályok

- Ez a repó **nyilvános**. Nem tartalmaz és nem is tartalmazhat szervercímet,
  tokent vagy könyvelési adatot – a kapcsolatot minden felhasználó a saját
  böngészőjében adja meg belépéskor.
- **Ide soha ne kerüljön** exportált riport, Excel, PDF vagy bármilyen adatot
  tartalmazó HTML.

## Frissítés

- Új verzió = az `index.html` cseréje.
- Az `index.html` Content-Security-Policy fejléce a beágyazott `<script>` blokk
  `sha256-…` ujjlenyomatát tartalmazza. Ha a script bármiben változik, a hash-t
  újra kell számolni, különben a böngésző nem futtatja a scriptet (üres oldal).
- A `CNAME` fájlt a GitHub Pages használja – ne töröld.
