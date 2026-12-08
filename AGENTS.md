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

- **Erkennung:** `buildborderless/CommunityForensics-DeepfakeDet-ViT` (ViT-S 384, ein Ausgang =
  Sigmoid „KI“) über transformers.js vom CDN, `dtype: "int8"` (~22 MB), Lizenz MIT. Wird direkt über
  `model`/`processor` aufgerufen, weil die Pipeline Softmax rechnen würde. Nicht die kaputte
  `onnx-community/…-ONNX`-Fassung nehmen (alte Gewichte, liefert ~50/50). Vorher: SMOGY (Swin,
  CC BY-NC) – im Vergleich (Dez. 2026, simuliert abgefilmt) 5 von 12 echten Fotos als KI,
  CommunityForensics 0 von 12; dafür erkennt es weniger KI-Bilder (abgefilmt 4 von 10 statt 9 von 10).
- **Engine tauschen** (z. B. Cloud-Dienst): nur die Funktion `kiWahrscheinlichkeit()` in
  `index.html` ersetzen. Sie bekommt ein Canvas und gibt 0…1 zurück.
- **Stufen:** `SCHWELLE_KI` (0,75) und `SCHWELLE_UNKLAR` (0,40) oben im Skript; die Skala-Zonen
  folgen automatisch. 0,75 als Kompromiss: 0,70 (mit SMOGY) markierte echtes Essen als KI, 0,85 ließ zu viele KI-Bilder durch.
  Beim Abdrücken mit Kamera wird die frische Messung mit den Live-Werten der letzten `MITTEL_MS`
  (2 s) gemittelt – kostet keine Extra-Messung.
  ≥ KI → „KI“ (+ Stimme beim Abdrücken), ≥ UNKLAR → „UNKLAR“, sonst „NICHT KI“.
- **Gemessen wird nur das Fadenkreuz** (mittleres Quadrat, 50 vmin, gezeichnet auf 440 px; das
  Modell schneidet mittig 384 px aus), bei Upload das ganze Bild unverzerrt.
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
Modelle einmal (~22 MB + ~11 MB), danach liegen sie im Browser-Cache.

Selbsttest: Beim Laden prüft `console.assert` Stufen-, Ziel-, Namens- und Mittelwert-Logik. Konsole
muss bis auf die 404 für `tokenizer_config.json` (transformers.js sucht sie, die Modelle haben keine)
fehlerfrei sein. Upload ohne Kamera testen: echtes Foto → eher „NICHT KI“, KI-Bild → eher „KI“.
Der Detektor irrt trotzdem, vor allem bei abgefilmten Dingen – kein Modell ist dafür trainiert.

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
