# Abfahrtsmonitor BTZ Weiterstadt

Übergabe-Dokument für die Weiterarbeit in Claude Code. Lege diese Datei als `CLAUDE.md` in den Projektordner, neben `index.html` und `worker.js`.

## Worum es geht

Ein Monitor für die Azubis im BTZ Weiterstadt (Handwerkskammer Frankfurt-Rhein-Main). Er zeigt Abfahrten des ÖPNV an drei Bushaltestellen in der Nähe und am Darmstädter Hauptbahnhof (nur Züge). Unten nimmt eine große Karte (ganze Breite, ca. halbe Höhe) die Fläche ein. Sie wechselt alle 20 s zwischen Verkehrslage (Raum Darmstadt, mit Fahrzeit-Schildern zu sechs Zielen am Rand in Richtung der Stadt) und den Fußwegen vom BTZ-Eingang zu den drei Haltestellen (für Azubis, die zum ersten Mal da sind). Er läuft auf einem alten iPad (Safari, Querformat, Vollbild über „Zum Home-Bildschirm"). Der Nutzer ist kein Entwickler: Änderungen sollen einfach bleiben, Einstellungen stehen oben in der Datei.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` (lokal oft `abfahrtsmonitor.html`) | Die ganze Seite in einer Datei (HTML, CSS, JS, keine Abhängigkeiten) |
| `worker.js` | Cloudflare Worker als Zwischenserver. Hängt die API-Schlüssel an, prüft die Herkunft, erlaubt CORS |
| `statistik.html` | Verspätungs-Statistik (eigene Seite, liest `/stats` vom Worker) |
| `ANLEITUNG.md` | Einspiel-Schritte für Cloudflare und GitHub (für den Nutzer) |
| `docs/Statistik-Datenbank-Anleitung.pdf`, `docs/TomTom-Schluessel-Anleitung.pdf` | PDF-Anleitungen für den Nutzer |
| `tests/` | `node:test` und Playwright-Tests, `tests/fixtures/` = echte Antworten vom 19.11.2026 (ohne Schlüssel) |
| `package.json` | nur Skripte `npm test`, `npm run check` (keine Abhängigkeiten) |

Auf GitHub muss die Seite `index.html` heißen, sonst gibt GitHub Pages einen 404.

## Architektur

```
iPad (Safari)  ->  GitHub Pages (index.html, statisch)
      |
      +-> Cloudflare Worker (rmv-proxy)  ->  RMV HAFAS (https://www.rmv.de/hapi): departureBoard, location.name, himSearch
      |        Secret RMV_KEY             ->  TomTom Routing (calculateRoute) und Kartenkacheln (Map Display, Traffic Flow)
      |        Secret TOMTOM_KEY
      |
      +-> Autobahn GmbH API (https://verkehr.autobahn.de/o/autobahn), ohne Schlüssel, direkt aus dem Browser (CORS *, geprüft)
```

Worker-Pfade:

| Pfad | Zweck | Kurzzeitspeicher |
|---|---|---|
| `/departureBoard` | RMV, unverändert | 30 s |
| `/location.name` | RMV, Haltestellensuche, **ohne** Herkunftsprüfung | – |
| `/messages?lines=WE1,X14` | himSearch gekürzt auf `{messages:[{head,lead,lines}]}`, nur aktuell gültige, nach Linie gefiltert | Rohdaten 10 min |
| `/route?origin=lat,lon&destination=lat,lon` | TomTom → `{min, delay}`; ohne Schlüssel 503 `{error:"kein Schlüssel"}` | 2 min |
| `/stats?art=fahrten\|fahrzeiten&tage=28\|91\|365\|0&wochentag=1..5` | Auswertung aus D1 (Binding `DB`); ohne DB 503 `{error:"keine Datenbank"}` | – |
| `/tile/base/z/x/y.png`, `/tile/traffic/z/x/y.png`, `/tile/incidents/z/x/y.png` | TomTom-Kacheln: Zoom 9–13 in Südhessen (`TILE_AREA`), Zoom 14–17 nur ums BTZ (`TILE_NAH`, Fußweg-Karte) | Browser 7 Tage / 2 min |

- Herkunftsprüfung: `Origin` oder `Referer` muss `ALLOWED_ORIGIN` sein, sonst 403.
- **Statistik (D1, Binding `DB`, Datenbank `abfahrten-statistik`):** Nach jeder *frischen* RMV-Antwort von `/departureBoard` schreibt der Worker im Hintergrund (`ctx.waitUntil`) jede Fahrt mit Echtzeit oder Ausfall in `fahrten` (Upsert, letzte Beobachtung zählt). Nach jeder frischen TomTom-Antwort von `/route` mit Parameter `name` eine Zeile in `fahrzeiten` (Berliner Ortszeit, Viertelstunde). Tabellen legt `ensureSchema` selbst an. Fehler beim Schreiben werden nur geloggt, der Monitor bleibt unberührt. Keine zusätzlichen RMV-Abrufe. Gesammelt seit Einrichtung durch den Nutzer (Vergangenheitsdaten gibt es bei RMV/Autobahn nicht).
- **Zeitplan (Cron Trigger `*/15 * * * *`, vom Nutzer im Dashboard einzurichten):** `scheduled()` fragt die Fahrzeiten zu `ZIELE` (im Worker, gleich wie `DESTINATIONS`) ab und speichert sie (nur mit `TOMTOM_KEY` und `DB`). `fahrzeiten` hat einen eindeutigen Index (dest, plan_date, slot): ein Wert je Viertelstunde, egal ob Monitor oder Zeitplan. `/stats?art=fahrzeiten` gruppiert nach Stunde (`slot` = "HH:00").
- Verkehrslinien: Worker nimmt `?d=1..20` als Dicke je Kachel an. Stil `TRAFFIC_STYLE = "relative"`, `TRAFFIC_THICKNESS = 10` außerhalb Darmstadts (vom Nutzer gewählt; 20 und 15 waren zu dick) (TomTom-Parameter `thickness` 1–20, nicht mit `relative0`).
- TomTom-Verbrauch mit Zeitplan und Ganztags-Karte: ca. 1.200 Routing-Abfragen/Tag (frei 2.500), ca. 4.000 Kacheln/Tag (frei 50.000).
- Cloudflares Cache-API wirkt auf `*.workers.dev` nicht. Der Worker merkt sich Antworten deshalb in einer `Map` im Arbeitsspeicher. Das hilft meistens, ist aber keine Garantie.

Warum der Worker: Der RMV erlaubt keine Abrufe direkt aus dem Browser (CORS, in der Seite als „Failed to fetch" sichtbar). Außerdem stehen die Schlüssel so nicht im öffentlichen Seitencode.

## Stand der Einrichtung

| Teil | Adresse / Name | Status |
|---|---|---|
| GitHub Pages | Repo `klik1994/Infobox`, Seite `https://klik1994.github.io/Infobox/` | läuft |
| Cloudflare Worker | `https://rmv-proxy.kevin-kuk.workers.dev` | läuft, RMV-Abfahrten kommen an (vom Nutzer bestätigt) |
| Secret `RMV_KEY` | im Worker | gesetzt |
| Secret `TOMTOM_KEY` | im Worker | vom Nutzer eingetragen (TomTom-Konto ohne Kreditkarte, 2.500 Routing-Abrufe und 50.000 Kacheln pro Tag frei) |
| `ALLOWED_ORIGIN` im Worker | `https://klik1994.github.io` | muss zur Seiten-Adresse passen |

## Was getestet ist und was nicht

Mit echten Daten geprüft (19.11.2026):
- RMV über den Worker: Abfahrten, `products=15` am Hbf (liefert nur RB/RE/S/ICE), Format der himSearch-Meldungen (`affectedStop` immer leer, Zuordnung daher über `affectedProduct[].line`).
- Autobahn-API: Feldnamen `title`, `subtitle`, `description`, CORS `*`.

Automatisch getestet (`npm test`): Worker-Logik mit nachgebautem `fetch`, Seite mit Playwright und Testdaten, Lesbarkeit bei 1024×768 und 1180×820.

Live getestet am 20.11.2026 (neuer Worker deployt, `TOMTOM_KEY` gesetzt): `/route` liefert Fahrzeiten für alle fünf Ziele, `/tile/base` und `/tile/traffic` liefern PNGs (Zoom 11 und 15), Herkunftsprüfung 403 ohne Origin, `/messages` liefert Meldungen. TomTom akzeptiert die klassischen Endpunkte (Routing v1, Map Display v1, Traffic v4); Orbis-Gegenstücke (`/maps/orbis/...?apiVersion=2`) wären als Ersatz bekannt. Den Schlüssel gibt es unter my.tomtom.com/keys („API & SDK Keys").

Noch nicht live getestet:
- Ob Safari auf dem iPad bei Kartenbildern den `Referer` mitschickt (sonst 403 bei den Kacheln).
- Scroll-Animation am Hauptbahnhof auf dem iPad.

## Konfiguration (Block `HIER EINTRAGEN` oben im `<script>`)

- `API_PROXY`: Adresse des Workers. Ist sie leer, geht es direkt zum RMV mit `ACCESS_ID` (funktioniert wegen CORS vermutlich nicht).
- `STOPS`: drei Bushaltestellen (IDs aus der RMV-Haltestellenliste, Spalte `HAFAS_ID`), je mit `lat/lon` (aus RMV), `linien` (Schild auf der Fußweg-Karte) und `gehzeit` (Minuten):
  - Lagerstraße `3024970`
  - Rudolf-Diesel-Str./BTZ `3015845`
  - Robert-Bosch-Straße/B42 `3024969` (in Weiterstadt-Riedbahn; die Haltestelle gibt es auch in anderen Orten)
- `HBF`: Darmstadt Hbf `3004734`, `max: 60` (Abruf), `show: 0` (= alle Züge der nächsten `DURATION_MIN` Minuten), `products: 12` (nur S-Bahn und Regionalzüge RE/RB, keine Fernzüge; Summe aus ICE 1, IC/EC 2, RE/RB 4, S 8; filtert der RMV selbst, live geprüft 20.11.2026). Eigene Spalte, die automatisch hin und her scrollt. Auf `null` setzen blendet sie aus.
- Weitere nützliche ID: Weiterstadt Bahnhof `3011327`.
- `ACTIVE_SCHEDULE`: Betriebszeit pro Wochentag, Mo–Do `15:15–16:10`, Fr `13:00–13:45`. Außerhalb: Pause, keine Abrufe.
- `MELDUNGEN = false`: Störungsmeldungen in den Spalten (vom Nutzer abgeschaltet, am iPad zu groß; `true` schaltet sie wieder ein).
- `KARTE.ganztags = true`: Karte, Verkehr und Fahrzeit-Schilder laufen den ganzen Tag; außerhalb der Betriebszeit Fahrzeiten nur alle `ROUTE_REFRESH_PAUSE_SECONDS = 900` s. Abfahrten weiter nur in der Betriebszeit. `ROUTE_DAILY_LIMIT = 900`.
- `KARTE_STADT = { zeigen: true, nord: 49.893, sued: 49.855, west: 8.605, ost: 8.690, dicke: 3 }` (10 und 5 wirkten am iPad überladen): dritte Kartenansicht „Verkehr Darmstadt" (`.map-view.stadt`, Zoom 13, alle Verkehrskacheln mit `?d=dicke`, mit Meldungen, ohne Fahrzeit-Schilder). Wechsel der Reihe nach Verkehr → Fußwege → Verkehr Darmstadt (`switchMapView`), je `KARTE.wechsel` s.
- `VERKEHRSMELDUNGEN = { zeigen: true, deckkraft: 1 }`: zusätzliche Ebene `.traffic-meldungen` über den Verkehrsfarben mit TomTom-Incident-Kacheln Stil `s0` (Symbole + betroffene Abschnitte), Worker-Pfad `/tile/incidents/z/x/y.png`, wird mit der Verkehrsebene nachgeladen.
- `STADT_DUENN = { lat: 49.8728, lon: 8.6512, radiusKm: 3, dicke: 6 }`: Im Kreis um Darmstadt zweite Verkehrsebene mit dünnen Linien (`/tile/traffic/...png?d=6`), weiche Masken (`-webkit-mask-image: radial-gradient`) auf `.traffic-grob` (außen) und `.traffic-fein` (innen). Außen gilt `TRAFFIC_THICKNESS` aus dem Worker. `null` = aus.
- `FAHRPLANWECHSEL = "2026-12-13"`: ab diesem Tag zeigen die Fußweg-Schilder `linienNeu` statt `linien` (Fahrplanwechsel Dez. 2026 laut RMV: WE1–WE4 an Robert-Bosch-Straße/B42 auf der Brücke, an Rudolf-Diesel-Str./BTZ nur noch F und FM). Abfahrten kommen ohnehin aktuell vom RMV.
- `STRICHMAENNCHEN = { zeigen: true, dauer: 8 }`: Bei jedem Wechsel auf die Fußweg-Ansicht laufen drei orange Strichmännchen gleichzeitig die Wege ab (`startWalkAnim`, `requestAnimationFrame`, Weg wird per `stroke-dasharray` mitgezeichnet), am Ziel erscheinen Schild und Treppen-Hinweise (`.wa-hidden`). `dauer` = Sekunden für den längsten Weg.
- `SONDERZEITEN`: `{ "JJJJ-MM-TT": ["von", "bis"] }` ersetzt an diesem Datum die Betriebszeit (z. B. früher Feierabend; 01.12.2026: 14:15–15:10).
- `TESTBETRIEB_BIS`: "JJJJ-MM-TTTHH:MM" – bis dahin aktiv auch außerhalb der Betriebszeit, läuft von selbst ab ("" = aus).
- `REFRESH_SECONDS = 45`, `MSG_REFRESH_SECONDS = 600`, `DURATION_MIN = 90`, `FETCH_TIMEOUT_SECONDS = 15`.
- `VERSPAETUNG_ROT_AB = 10`: Minutenanzeige der Abfahrten eingefärbt, pünktlich grün, stufenlos bis rot ab dieser Verspätung (`delayColor`).
- `ABKUERZUNGEN`: Kürzel für Fahrtziele (Darmstadt → DA, Hauptbahnhof → Hbf, Bahnhof → Bf, Frankfurt (Main) → FFM).
- `FOOTER`: `"fahrzeit"` (Standard: Kacheln und Karte, ohne TomTom-Schlüssel automatisch Lauftext), `"verkehr"` (Autobahn-Lauftext) oder `"aus"`.
- Autobahn: `AUTOBAHNEN = ["A5", "A67"]`, `AUTOBAHN_FILTER` (Ortsnamen aus den Kreisen Bergstraße, Groß-Gerau, Darmstadt), `AUTOBAHN_MAX`, `TICKER_SPEED`.
- Fahrzeit: `ORIGIN` (BTZ-Eingang Rudolf-Diesel-Straße 30, 49.90026 / 8.61292; vorher stand hier versehentlich die Lage der Haltestelle), `DESTINATIONS` (Frankfurt NW-Kreuz [Nordwestkreuz A5/A66, 50.1357/8.5923], Heppenheim, Mannheim, Groß-Gerau, Erbach im Odenwald, Dieburg; vom Nutzer gewählt; ungefähre Stadtmitten), höchstens 6, `GREEN_UNTIL_MIN = 2`, `RED_AT_DELAY_MIN = 15`, `ROUTE_REFRESH_SECONDS = 300`.
- `RICHTUNG_ZUM_BTZ_BIS = 12`: bis 12 Uhr Fahrzeiten von den Orten **zum BTZ** (Name in der Statistik „Ort → BTZ", Pfeile zeigen Richtung BTZ, „Stand … · zum BTZ"), ab 12 Uhr vom BTZ. Umstellung prüft auch der 15-s-Takt (sofort um 12 Uhr). Worker-Zeitplan entsprechend mit `ZUM_BTZ_BIS = 12`.
- Karte: `KARTE = { zeigen, nord: 49.93, sued: 49.80, west: 8.57, ost: 8.87, aktualisieren: 300, wechsel: 20 }` (Raum Darmstadt). Die Seite wählt den Zoom so, dass das ganze Gebiet sichtbar ist. `wechsel: 0` = nur Verkehr.
- `FUSSWEGE` (unter dem Einstellungsblock, nicht ändern): Wege als `[Breite, Länge]` je Haltestellen-ID, aus OpenStreetMap (OSRM Fußgänger, 20.11.2026), geprüft. Robert-Bosch-Straße: Haltestelle liegt auf der B42-Brücke, je Fahrtrichtung eine Treppe (`treppen`): Nach Luftbild des Nutzers (20.11.2026): Weg geht die Robert-Bosch-Str. hinunter, am Nordrand der B42 Zipfel nach rechts zur Nord-Treppe (Bussteig, OSM 49.89799/8.60980; Hinweis oberhalb: „Richtung Erzhausen / Worfelden"), dann durch die Unterführung und am Südrand Zipfel nach rechts zur Süd-Treppe (Hinweis unterhalb: „Richtung DA Schloss"). Nordrand der B42 dort bei Breite 49.89806 (aus OSM-Kachel gemessen). Kein Haltestellenpunkt bei dieser Haltestelle, damit die Zipfel sichtbar bleiben. OSM kennt die Treppen nicht und rechnet 1,5 km Umweg; der Weg ist deshalb von Hand gekürzt. Rohdaten und Bilder in `docs/entwurf/`.
- Farben: CSS-Variablen im `:root`-Block, Farbschema „4l" (vom Nutzer am 20.11.2026 aus mehreren Varianten gewählt): Anthrazit `#1C1F24` (Hintergrund), Spalten `#272B32`, orange Spaltenköpfe `#FF8D24` mit dunkler Schrift, weiße Liniennummern, Schrift `#F4F5F7`, Verspätung `#FF6B5E`, „jetzt" `#3CCB75`. **Kein Blau** (Wunsch des Nutzers; ein Test prüft das). Fußwege anthrazit mit weißem Rand. Varianten-Bilder in `docs/entwurf/`.

## Wichtige Grenzen

- **RMV: maximal 500 Abrufe pro Tag.** Jede Haltestelle zählt pro Aktualisierung einen Abruf. Mit 4 Spalten, 45 Sekunden Intervall und 55 Minuten Laufzeit sind das etwa 290 Abrufe pro Tag. Deshalb die Betriebszeit und die Sicherheitsgrenze `DAILY_LIMIT = 450` (zählt per `localStorage` nur auf dem jeweiligen Gerät).
- **TomTom:** Eigene Grenze `ROUTE_DAILY_LIMIT = 300` pro Gerät. Verbrauch ca. 55 Routing-Abrufe und ca. 150–400 Kacheln pro Betriebstag. HERE verlangt inzwischen eine Kreditkarte und wurde deshalb ersetzt.
- Die Autobahn-API liefert nur Autobahnen, keine Bundesstraßen (B42) und keine Stadtstraßen.

## Funktionsweise (Kurzüberblick)

- `fetchJson()` ist der einzige Weg ins Netz: Zeitlimit per AbortController, Fehler tragen `.status` und `.body`.
- `refresh()` überspringt sich, solange die vorige Runde läuft. `doRefresh()` holt alle Haltestellen mit `Promise.allSettled`, `render()` baut die Spalten neu, `renderHbf()` hält die Hbf-Liste als bestehendes Element, damit das Scrollen nicht neu startet. `rowFor()` baut jede Abfahrtszeile.
- `parseDeparture()` liest `ProductAtStop.line` (sonst `catOut`, z. B. „ICE"), `direction` (mit `ABKUERZUNGEN`), `date/time`, `rtDate/rtTime`, `cancelled`.
- `loadMessages()` läuft nach der ersten erfolgreichen Runde und schickt die angezeigten Linien an `/messages`.
- `maybeReload()`: Seite älter als 20 h und außerhalb der Betriebszeit → `location.reload()`.
- Fahrzeit: `loadRoutes()` → `/route`. Antworten alle Ziele mit 503 „kein Schlüssel", ruft die Seite `startTicker()` auf (Autobahn-Lauftext). Farbe per HSL von Grün (Hue 135) bis Rot (0). `renderRoutes()` setzt die Schilder in `.route-layer` der Verkehrsebene; `placeCityLabels()` legt sie an die Stadt (wenn im Ausschnitt) oder an den Rand auf der Linie BTZ→Stadt mit Pfeil (`arrowFor`) und schiebt sie entlang der Kante, bis nichts überdeckt ist. „Stand hh:mm" oben rechts. Mit `KARTE.zeigen: false` erscheinen die Fahrzeiten als Kachelreihe (`footer.split.nomap`).
- Karte: `mapLayout(k, w, h, zMin, zMax)` (Web-Mercator, Kachel 256 px) wählt Zoom und Skalierung. `buildMap()` baut zwei `.map-view`-Ebenen: Verkehr (`buildTileLayer` mit Verkehrskacheln) und Fußwege (`buildWalkLayer`: Kacheln Zoom 15–17, SVG-Wege, Haltestellenschilder mit Linien und Gehzeit, platziert mit geringster Überdeckung). `switchMapView()` wechselt per `mapSwitchTimer`, `refreshTrafficLayer()` lädt die Verkehrsebene nach. Die Fußweg-Ansicht zeigt den Hinweis © OpenStreetMap (ODbL-Pflicht).
- Hilfsmodus: `?suche=Haltestellenname` an die Seiten-Adresse hängen zeigt Haltestellen mit ID.

## Bekannte Risiken und offene Punkte

1. **Alter RMV-Schlüssel steht im Git-Verlauf des öffentlichen Repos.** Neuen Schlüssel beim RMV beantragen, in den Worker unter `RMV_KEY` eintragen, den alten sperren lassen. Niemals Schlüssel in `index.html` oder `worker.js` schreiben.
2. Nach dem Einspielen: TomTom-Pfade live prüfen (`curl -H "Origin: https://klik1994.github.io" …/route?...`), Kartenkacheln auf dem iPad prüfen.
3. Kartengebiet und Abkürzungen mit dem Nutzer am echten Gerät abstimmen.

## Ideen, die besprochen wurden

- Linienfilter am Hauptbahnhof (zum Beispiel nur RB75 und S3).
- Weiterstadt Bahnhof als weitere Spalte.
- Logo der Handwerkskammer einbauen (nur nach Rücksprache mit der Kommunikation).

## Arbeitsregeln für dieses Projekt

- Alles bleibt eine einzelne HTML-Datei ohne Build-Schritt.
- Einstellungen gehören in den Block `HIER EINTRAGEN`, mit Kommentar auf Deutsch.
- Texte in der Oberfläche auf Deutsch, du-Form vermeiden, sachlich.
- Nach jeder Änderung `npm run check` (Syntax) und `npm test` (Worker- und Seitentests, Playwright ist vorinstalliert) ausführen.
- Keine Schlüssel in Dateien oder Commits.
