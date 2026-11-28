# Chill Garden – könyvelési műszerfal

Statikus dashboard a Chill Garden MCP szerverhez, GitHub Pagesen:
https://dashboard.chillgarden.net

- A fájl **nem tartalmaz** szerver-URL-t, tokent vagy könyvelési adatot.
  A kapcsolatot minden felhasználó a saját böngészőjében adja meg (localStorage).
- **Ide soha ne kerüljön** exportált riport, Excel vagy adatot tartalmazó HTML.
- Frissítés: `index.html` cseréje. Ha a `<script>` blokk változik, a CSP-ben
  lévő `sha256-…` hash-t újra kell számolni, különben a böngésző nem futtatja a scriptet.
