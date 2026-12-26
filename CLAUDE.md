# CLAUDE.md

Diese Datei gibt Claude Code Orientierung für die Arbeit in diesem Repository.

## Projekt

Lokal laufende HTML-App: ein **Taktik-Board für Floorball**. Die App läuft komplett im Browser, ohne Backend und ohne Server-Abhängigkeit (Aufruf per Doppelklick auf `index.html` oder über einen einfachen lokalen Webserver).

## Technische Rahmenbedingungen

- Reines HTML, CSS und JavaScript (Vanilla), kein Build-Schritt, kein Framework – sofern hier nichts anderes festgelegt wird.
- Keine externen Abhängigkeiten zur Laufzeit (kein CDN), damit die App offline funktioniert.
- Daten (z. B. gespeicherte Taktiken) werden lokal gehalten, z. B. `localStorage` oder Export/Import als Datei.
- Zeichnen des Spielfelds bevorzugt über Canvas oder SVG.

## Projektstruktur

```
floorball-board/
├── CLAUDE.md        # Diese Datei
├── Startprompt.md   # Ausgangsbeschreibung / Anforderungen an die App
└── index.html       # Einstiegspunkt der App (noch anzulegen)
```

Die Struktur wird erweitert, sobald Code entsteht – bitte hier aktuell halten.

## Arbeitsweise

- Sprache der Kommunikation und der UI-Texte: **Deutsch**. Code-Bezeichner und Kommentare auf Englisch oder Deutsch, aber einheitlich.
- Zuerst `Startprompt.md` lesen; sie beschreibt Ziel und Anforderungen.
- Änderungen klein und nachvollziehbar halten; bei unklaren Anforderungen nachfragen statt raten.
- Kein unnötiger Code, keine Features, die nicht gewünscht wurden.

## Floorball-Domänenwissen

### Spielfeldmaße
- Maße: 40 x 20 Meter
- Darstellung im Querformat
- Der Rand Bande besitzt vier deutlich abgerundete Ecken.
- Eine gerade Linie verläuft exakt durch die Mitte des Spielfeldes und verbindet die beiden langen Spielfeldseiten.
- Genau auf der Mittellinie befindet sich im geometrischen Zentrum des Spielfeldes ein kleiner kreisförmiger Anspielpunkt.
- exakt senkrechte Draufsicht

### Tore und Torbereiche

An beiden kurzen Seiten befindet sich jeweils ein Floorballtor.

Beide Tore sind:
- Exakt mittig zur Spielfeldbreite positioniert.
- Spiegelbildlich zueinander angeordnet.
- Mit der Toröffnung jeweils in Richtung Spielfeldmitte ausgerichtet.
- 160 cm breit, 65 cm tief (Draufsicht; die 115 cm Höhe sind nicht sichtbar).
- Torlinie 2,85 m von der kurzen Bande entfernt; das Tor steht mit der Öffnung auf der Torlinie, der Korpus liegt dahinter.

Zu jedem Tor gehören zwei ineinanderliegende rechteckige Markierungsbereiche.

#### Torraum (großes Rechteck)
- Abmessungen: 4 Meter (Tiefe) × 5 Meter (Breite).
- Das Tor steht am hinteren Rand, aber **innerhalb** dieses Rechtecks: Die Hinterkante des Rechtecks liegt auf der Rückseite des Tors (Torlinie − 0,65 m).
- Symmetrisch zur Spielfeldlängsachse positioniert.

#### Kleiner Strafraum (Torhüterraum)
- Abmessungen: 1 Meter (Tiefe) × 2,5 Meter (Breite).
- Liegt innerhalb des Torraums, direkt vor dem Tor (beginnt an der Torlinie).
- Exakt mittig zum Tor ausgerichtet.


#### Anspielpunkte
Es gibt insgesamt sieben Anspielpunkte:

1. Einen zentralen Anspielpunkt in der Mitte des Spielfeldes.
2. Zwei Anspielpunkte auf der gedachten Verlängerung der Torlinie am linken Spielfeldende.
3. Zwei Anspielpunkte auf der gedachten Verlängerung der Torlinie am rechten Spielfeldende.

Die vier äußeren Anspielpunkte befinden sich jeweils 1,5 Meter von den langen Spielfeldbanden entfernt.

Die Anspielpunkte werden als kleine, klar erkennbare Kreuze dargestellt.


## Befehle

- App starten: `index.html` im Browser öffnen, oder optional `python3 -m http.server 8000` im Projektordner und dann `http://localhost:8000` aufrufen.
