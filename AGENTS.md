# Das ist KI! – Agenten-Leitfaden

## Was ist das?

Ein Handmessgerät im Geist von Radarpistole und Wärmebildkamera: Man zielt mit dem Fadenkreuz
auf etwas im Raum, das Gerät zeigt live an, wie „KI-generiert“ es wirkt. Beim Abdrücken wird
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

- **Erkennung:** `onnx-community/SMOGY-Ai-images-detector-ONNX` (Swin, Labels `artificial`/`human`)
  über transformers.js vom CDN, `dtype: "q8"` (~93 MB). Lizenz des Modells: CC BY-NC 4.0 –
  nur nicht-kommerziell.
- **Engine tauschen** (z. B. Cloud-Dienst): nur die Funktion `kiWahrscheinlichkeit()` in
  `index.html` ersetzen. Sie bekommt ein Canvas und gibt 0…1 zurück.
- **Stufen:** `SCHWELLE_KI` (0,85) und `SCHWELLE_UNKLAR` (0,40) oben im Skript; die Skala-Zonen
  folgen automatisch. 0,85 statt 0,70, weil abgefilmtes echtes Essen zu oft als KI galt.
  Beim Abdrücken mit Kamera wird über `ABZUG_BILDER` (3) Bilder gemittelt.
  ≥ KI → „KI“ (+ Stimme beim Abdrücken), ≥ UNKLAR → „UNKLAR“, sonst „NICHT KI“.
- **Gemessen wird nur das Fadenkreuz** (mittleres Quadrat, 50 vmin), bei Upload das ganze Bild.
- **Gegenstände:** `onnx-community/dfine_s_coco-ONNX` (D-FINE S, COCO 80 Klassen, `q8` ~11 MB) läuft
  auf dem sichtbaren Sucher-Ausschnitt. Nur der kleinste Gegenstand unter der
  Fadenkreuz-Mitte bekommt einen Rahmen mit deutschem Namen (`DEUTSCH`), der Name steht auch über
  dem Messwert. Die Ausgabe wird selbst mit Sigmoid ausgewertet, weil transformers.js
  D-FINE wie DETR (Softmax) behandelt. Der nano-Export taugt nicht (Doppel-Treffer, schwach).
  Beide Modelle laufen nacheinander über dieselbe Kette; fällt der Erkenner aus, misst das Gerät weiter.
- **Abzug:** Tippen/Klicken, Leertaste oder Enter. So passt jeder Knopf, der sich als
  Tastatur meldet (Pi-Taster, USB-Fußschalter, Bluetooth-Auslöser).
- **Look:** Designsprache Dieter Rams / Braun – warmes Gehäusegrau, Sucher als dunkles Fenster,
  Helvetica in 400/500, runde Tasten mit Beschriftung darunter. **Eine** Signalfarbe (Orange
  `#d64c18`) nur für Abzug, KI-Zone der Skala und Stufe „KI“. Signatur: Senderskala 0–100 mit
  Nadel. Live-Wert grau, abgedrückter Wert schwarz. Keine weiteren Farben ohne Grund.

## Starten & Testen

```bash
python3 -m http.server 8000
```

Dann `http://localhost:8000`. Kamera braucht HTTPS oder `localhost`. Beim ersten Start laden die
Modelle einmal (~93 MB + ~11 MB), danach liegen sie im Browser-Cache.

Selbsttest: Beim Laden prüft `console.assert` die Stufen-Logik. Konsole muss fehlerfrei sein.
Upload ohne Kamera testen: echtes Foto → eher „NICHT KI“, KI-Bild → eher „KI“. Der Detektor irrt
oft (Stichprobe Dez. 2026: 3 von 5 KI-Bildern erkannt, 1 von 2 echten Fotos als KI markiert).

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
