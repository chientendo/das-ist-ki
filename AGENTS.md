# Das ist KI! – Agenten-Leitfaden

## Was ist das?

Ein Handmessgerät im Geist von Radarpistole und Wärmebildkamera: Man zielt mit dem Fadenkreuz
auf etwas im Raum, das Gerät zeigt live an, wie sehr es nach **AI-Slop** aussieht (glatt,
generisch, kitschig, Stockfoto-Ästhetik). Gemessen wird der Stil, nicht die Herkunft – die lässt
sich durch eine Kamera nicht zuverlässig bestimmen (Tests Dez. 2026). Beim Abdrücken wird
gemessen – über der Schwelle ruft eine Stimme **„Das ist KI!“**.

Projekt im Kurs BK30 „Truly New Bauhaus“ (HTW). Ausstellungsstück, Werkzeug und Kommentar
zugleich: Das Gerät misst *alles*, auch echte Gegenstände. Dass die Zahl dort Unsinn ist,
ist gewollt und Teil der Aussage – nicht „wegfixen“.

## Aufbau

| Datei | Zweck |
|---|---|
| `index.html` | Die ganze App: HTML, CSS, JS (ES-Module), kein Build-Schritt |
| `das-ist-ki.m4a` | Der Ruf (eigene Aufnahme, Stille geschnitten, normalisiert). Fehlt sie oder blockt der Browser, spricht die Browser-Stimme |
| `AGENTS.md` | Diese Datei. `CLAUDE.md` verweist nur hierher |

- **Slop-Messung:** CLIP `Xenova/clip-vit-base-patch32` (q8, Bild ~89 MB + Text ~65 MB) über
  transformers.js vom CDN. Das Fadenkreuz-Bild wird mit den Beschreibungen `SLOP_TEXTE` und
  `NORMAL_TEXTE` oben im Skript verglichen (Kosinus × 100, Softmax); Slop = Anteil der Slop-Texte.
  Die Texte sind Gestaltungsmaterial – frei ändern, am Gerät testen. Textvektoren einmal beim Start.
  Test (Dez. 2026, simuliert abgefilmt, ab 0,75): 7 von 10 KI-Bildern, 2 von 12 echten Fotos
  (glatte Stock-Porträts – gewollt), 1 von 12 Alltagsfotos (COCO). ~0,3 s pro Messung.
  Vorher: KI-Detektoren (SMOGY, CommunityForensics) – abgefilmt entweder viele Fehlalarme oder
  wenig Treffer. CLIP B/16 war abgefilmt schlechter als B/32.
- **Engine tauschen** (z. B. Cloud-Dienst): nur die Funktion `slopWert()` in
  `index.html` ersetzen. Sie bekommt ein Canvas und gibt 0…1 zurück.
- **Stufen:** `SCHWELLE_SLOP` (0,75) und `SCHWELLE_UNKLAR` (0,55, gewöhnliche Fotos liegen um 0,5)
  oben im Skript; die Skala-Zonen folgen automatisch.
  Beim Abdrücken mit Kamera wird die frische Messung mit den Live-Werten der letzten `MITTEL_MS`
  (2 s) gemittelt – kostet keine Extra-Messung.
  ≥ SLOP → „Slop“ (+ Stimme beim Abdrücken), ≥ UNKLAR → „Unklar“, sonst „Kein Slop“.
- **Gemessen wird nur das Fadenkreuz** (mittleres Quadrat, 50 vmin), bei Upload das mittlere
  Quadrat. Beides direkt auf 224 px gezeichnet (CLIP-Eingabe) – über 640 px skaliert wich der Wert ab.
- **Gegenstände:** `onnx-community/dfine_s_coco-ONNX` (D-FINE S, COCO 80 Klassen, `q8` ~11 MB) läuft
  auf dem sichtbaren Sucher-Ausschnitt. Nur der kleinste Gegenstand unter der
  Fadenkreuz-Mitte bekommt einen Rahmen mit deutschem Namen (`DEUTSCH`), der Name steht auch über
  dem Messwert. Die Ausgabe wird selbst mit Sigmoid ausgewertet, weil transformers.js
  D-FINE wie DETR (Softmax) behandelt. Der nano-Export taugt nicht (Doppel-Treffer, schwach).
  Beide Modelle laufen nacheinander über dieselbe Kette; fällt der Erkenner aus, misst das Gerät weiter.
- **Abzug:** Tippen/Klicken, Leertaste oder Enter. So passt jeder Knopf, der sich als
  Tastatur meldet (Pi-Taster, USB-Fußschalter, Bluetooth-Auslöser).
- **Look:** Kompakt-Digitalkamera um 2003 (kein bestimmtes Modell nachbauen) – silbern gebürstetes
  Gehäuse mit eingeprägtem Schriftzug, Display mit schwarzem Rahmen und Einblendungen (Modus-Kasten,
  Akku, oranger Datumsstempel), Fokus-Ecken als Fadenkreuz (weiß → grün wenn gemessen → orange bei
  Slop). Messwert auf grün-grauem Status-LCD mit Segmentziffern und Geister-„888“, Stufe „Slop“
  blinkt invertiert (nicht bei reduzierter Bewegung). Chromtasten mit Beschriftung darunter,
  Auslöser mit orangem Ring. Signalorange `#d64c18` nur für Auslöser-Ring und Stufe „Slop“.
  Live-Wert blass, abgedrückter Wert satt. Keine weiteren Farben ohne Grund.

## Starten & Testen

```bash
python3 -m http.server 8000
```

Dann `http://localhost:8000`. Kamera braucht HTTPS oder `localhost`. Beim ersten Start laden die
Modelle einmal (~154 MB + ~11 MB), danach liegen sie im Browser-Cache.

Selbsttest: Beim Laden prüft `console.assert` Stufen-, Slop-, Ziel-, Namens- und Mittelwert-Logik. Konsole
muss bis auf die 404 für `tokenizer_config.json` (transformers.js sucht sie, die Modelle haben keine)
fehlerfrei sein. Upload ohne Kamera testen: gewöhnliches Foto → eher „Kein Slop“/„Unklar“, glattes KI-Bild →
eher „Slop“. Das ist ein Geschmacksurteil über Beschreibungen, keine Herkunftsprüfung.

Hinweis: Das Projekt liegt auf einem externen Laufwerk. Der Server muss aus einer Shell mit
Laufwerkszugriff gestartet werden (sonst scheitert `http.server` an `getcwd`).
Die Browser-Vorschau in Claude blockt die Kamera – Live-Modus auf echtem Gerät testen.

## Veröffentlichung

GitHub Pages, Repo `chientendo/das-ist-ki` (öffentlich). Nur nach ausdrücklichem Okay der
Nutzerin/des Nutzers pushen.

## Zielhardware (später)

Raspberry Pi 5 + Kameramodul + kleines Display + Lautsprecher + Taster, Chromium im
Kiosk-Modus mit derselben `index.html`. Pi Zero ist zu schwach. Auf dem Pi ggf. `espeak-ng`
für die Browser-Stimme installieren oder gleich die MP3 nutzen. Für echtes Offline das Modell
und transformers.js lokal ablegen (`env.localModelPath`).

## Arbeitsweise: Ponytail

Für jeden Agenten in diesem Ordner gilt das Ponytail-Prinzip (fauler Senior-Dev):

1. Braucht es das überhaupt? Nichts bauen, was niemand verlangt hat – kurz benennen statt bauen.
2. Gibt es das schon im Projekt? Dann so nutzen wie der umliegende Code.
3. Plattform/Standardbibliothek vor eigener Lösung. Keine neue Abhängigkeit für ein paar Zeilen.
4. Sonst: der kleinste Code, der vollständig funktioniert.

- Keine Abstraktionen, Optionen, Configs oder „für später“-Code ohne Auftrag.
- Kommentare nur für das *Warum*, eine Zeile.
- Abkürzungen mit bekannter Grenze markieren: `shortcut: <Grenze>, <wann aufrüsten>`.
- Neue nicht-triviale Logik bekommt einen kleinen Selbsttest (`console.assert`).
- Nie kürzen: Fehlerbehandlung, Barrierefreiheit, Sicherheit, alles Verlangte.
- Antworten an Menschen kurz; am Ende sagen, was ausgelassen oder nicht geprüft wurde.

Sprache im Projekt: Deutsch (UI, Kommentare, Doku).
