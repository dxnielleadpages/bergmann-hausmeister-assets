# Bergmann Hausmeister · Brand-Assets

Logos, Fotos, Illustrationen und Icons für [bergmann-hausmeister.de](https://bergmann-hausmeister.de), Designsystem Version 1.0 (freigegeben 26.11.2026).

Der Ordner `public/` hat dieselbe Struktur wie `public/` im Next.js-Projekt aus `v0.md`. Alle Pfade im Referenzcode (`/logo/bergmann-logo.png`, `/photos/…`) passen direkt.

## Für v0

Diesen Absatz in den Chat kopieren:

> Alle Bilder, Logos, Illustrationen und Icons liegen öffentlich unter https://github.com/dxnielleadpages/bergmann-hausmeister-assets. Übernimm den Ordner `public/` 1:1 in das Projekt. Rohdateien gibt es unter `https://raw.githubusercontent.com/dxnielleadpages/bergmann-hausmeister-assets/main/public/<pfad>`. Keine Stockfotos, Platzhalter-Dienste oder KI-Bilder hinzufügen. Illustrationen auf der Website bleiben Code-SVG aus `lib/illustrations.ts` (`<Illu scene="…" />`); die SVG/PNG-Dateien in `public/illustrations/` sind statische Exporte für Stellen ohne Code (Open-Graph-Bild, Social, PDF, E-Mail) und die Vorlage, an der neue Szenen gemessen werden.

Basis-URL für Rohdateien:

```
https://raw.githubusercontent.com/dxnielleadpages/bergmann-hausmeister-assets/main/public/
```

## Logo

| Datei | Größe | Einsatz |
|---|---|---|
| `public/logo/bergmann-logo.png` | 1000 × 228, transparent | Standard auf Weiß und `#F1F6FD` (Nav, Footer) |
| `public/logo/bergmann-logo-white.png` | 1000 × 228, transparent | ganz weiß, auf Bergmann-Blau `#2D6CC6` |
| `public/logo/bergmann-logo-on-dark.png` | 1000 × 228, transparent | blaue Wortmarke, weiße Zeile, nur auf dunklen Flächen (`#12151B`), nicht auf Blau |
| `public/logo/bergmann-house.svg` | 120 × 100, Vektor | Haus-Zeichen allein, Strich `#377CDA` |
| `public/favicon.svg` | 120 × 100, Vektor | Favicon (dasselbe Haus-Zeichen) |

Logo nicht verzerren, nicht neu einfärben, nicht nachbauen.

## Fotos

| Datei | Größe | Einsatz |
|---|---|---|
| `public/photos/andreas-bergmann-1600.jpg` | 1600 × 1600 | Porträt in der blauen Sektion (Web) |
| `public/photos/andreas-bergmann.jpg` | 2880 × 2880 | Original für Druck und Zuschnitte |
| `public/photos/hero-hunsrueck-landweisen.jpg` | 2880 × 1920 | Hunsrück-Landschaft, Reserve. In 1.0 nicht verwendet (der Hero ist die Illustration `objekt`) |
| `public/photos/placeholder/t1-altbau-witten.jpg` … `t6-garden.jpg` | 960 bis 1400 breit | Kundenstimmen, **Platzhalter** mit Schild „Platzhalterbild“, bis echte Objektfotos da sind |

Zuordnung der Platzhalter zu den Kundenstimmen: Galina M. `t2-mfh-freising` · Jürgen B. `t4-mfh-freising-30` · H. F. `t3-staircase` · Frank H. `t6-garden` · P. M. `t5-renovated-room` · B. F. `t1-altbau-witten`.

## Illustrationen

Statische Exporte der Code-Szenen im Endzustand. Farben sind fest eingebrannt, kein Stylesheet nötig. Jede SVG ist gegen die Live-Szene gemessen (Abweichung unter 0,4 % der Pixel, nur Kantenglättung). PNG in doppelter Auflösung.

| Datei | Format | Zeigt |
|---|---|---|
| `treppenhaus` | 400 × 300 | Wischmopp wischt eine Stufe, Stufe glänzt |
| `rasen` | 400 × 300 | Rasenmäher hat eine Bahn gemäht |
| `hecke` | 400 × 300 | elektrische Heckenschere am Kugelbaum, Krone rund |
| `reparatur` | 400 × 300 | Ringschlüssel hat die Mutter angezogen |
| `sanierung` | 400 × 300 | Farbroller, überlappende Bahnen, eine Fläche |
| `winter` | 400 × 300 | Schneeschieber hat den Weg geräumt, Splitt liegt |
| `tonnen` | 400 × 300 | Tonne steht an ihrem Platz, Deckel zu |
| `reinigung` | 400 × 300 | Besen hat das Laub von den Platten gekehrt |
| `lot` | 1000 × 1000 | CTA „Alles im Lot“: Werkzeugwand im Bergmann-Haus, Licht an |
| `objekt` | 1140 × 880 | Hero: Haus im Schnitt, alle Zonen in Ruhe |
| `objekt-garten`, `-hecke`, `-sanierung`, `-reparatur`, `-treppenhaus`, `-tonnen`, `-winter` | 1140 × 880 | Hero mit genau einer aktiven Zone |

Hintergrund: Karten und Hero `#F1F6FD`, `lot` Weiß (wie in der CTA-Karte). `manifest.json` listet alle Dateien mit Format und Beschreibung.

Regeln, falls etwas Neues gebraucht wird: genau ein Werkzeug erledigt genau eine Leistung, Orange `#FE9C22` nur am arbeitenden Teil, Licht von links oben, 2.5D-Vorderansicht, keine Konturen, keine Personen, kein Text. Neue Szenen nur mit dem Kit nach `v0-illustrationen.md`, nie als KI-Bild.

## Icons

`public/icons/*.svg`: 15 Icons, Phosphor Bold und das WhatsApp-Logo von Simple Icons, `fill="currentColor"` (inline einsetzen, Farbe über CSS, im System `#2D6CC6` oder `#2560B4`). Als `<img>` erscheinen sie schwarz.

`phone`, `chat` (WhatsApp), `mail`, `pin`, `left`, `right`, `menu`, `close`, `stairs`, `plant`, `scissors`, `wrench`, `roller`, `snow`, `trash`.

## Farben und Schrift

`tokens.json` enthält alle Werte (Design-Tokens-Format). Kurzfassung:

| Rolle | Wert |
|---|---|
| Aktion (Buttons, blaue Sektion) | `#2D6CC6` |
| Logo-Blau, Illustrationen | `#377CDA` |
| Tonfläche | `#F1F6FD` |
| Orange, nur Werkzeug in Illustrationen | `#FE9C22` |
| Text | `#12151B` |
| Sekundärtext | `#5E6572` |

Schriften: **Schibsted Grotesk** (Headlines 700, Buttons 600) und **Inter** (Text 400), beide über Google Fonts.

## Lizenzen

| Datei | Quelle | Lizenz |
|---|---|---|
| Logos, `favicon.svg` | Bergmann Hausmeisterservice | Eigentum des Kunden, nur für Bergmann Hausmeisterservice |
| `andreas-bergmann*.jpg` | Bergmann Hausmeisterservice | Eigentum des Kunden, nur für Bergmann Hausmeisterservice |
| Illustrationen | eigene Arbeit für Bergmann Hausmeisterservice | nur für Bergmann Hausmeisterservice |
| `hero-hunsrueck-landweisen.jpg` | Wikimedia Commons, „Naturschutzgebiet Landweisen mit Blick auf die Berge des Hunsrück-Mittelgebirges“, BlackLights8 | CC0 |
| `t1-altbau-witten.jpg` | Wikimedia Commons, „Witten Haus Ardeystrasse 106 und 108“ | CC0 |
| `t2-mfh-freising.jpg` | Wikimedia Commons, „Dr.-von-Daller-Straße 20 & 22 (Freising)“ | CC0 |
| `t3-staircase.jpg` | rawpixel, „Staircase apartment“ | CC0 |
| `t4-mfh-freising-30.jpg` | Wikimedia Commons, „Dr.-von-Daller-Straße 30 (Freising)“ | CC0 |
| `t5-renovated-room.jpg` | StockSnap, „Room Window“ | CC0 |
| `t6-garden.jpg` | rawpixel, „white house garden“ | CC0 |
| Icons | Phosphor Icons (MIT), Simple Icons (CC0) | MIT / CC0 |

Das Repository ist öffentlich, damit v0 die Dateien laden kann. Die Kunden-Assets sind damit nicht zur freien Verwendung freigegeben.
