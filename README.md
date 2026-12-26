# knitting-sim

Webseite zum Entwerfen handstrickbarer Pullover: Foto oder Muster wählen, auf einem 3D-Pullover ansehen, nach eigener Maschenprobe und Größe stricken.

- 3D-Ansicht mit einzelnen Maschen (WebGL 2)
- Strickschrift mit Pixel-Editor (Stift, Füllen, Pipette, Original, Rückgängig), Export als PNG mit Raster
- Berechnete Anleitung und Garnbedarf
- Export als Strickmuster-PDF (A4) mit Titelbild, Schnittmaßen, Anleitung und Strickschrift mit Symbolen
- Startpullover „Binges“ (Hundemotiv), dazu ein Bergmotiv und mehrere Muster
- Eigene Vorlagen im Browser, Entwürfe als JSON-Datei sichern und laden
- Reihenzähler, der pro Reihe Farben, Maschenzahl und Technik (Fair Isle oder Intarsie) zeigt

## Sockenmodus

Umschalter oben links. Die Form ist nicht gezeichnet, sondern entsteht aus der Konstruktion: Jede Masche ist ein Punkt, benachbarte Maschen und Reihen sind Federn mit der Länge aus der Maschenprobe. Das Netz wird leicht aufgeblasen und entspannt sich.

- Käppchenferse mit einstellbarer Höhe und Breite der Fersenwand, Mittelmaschen, aufgenommenen Maschen und Abnahmen im Zwickel
- Beinlänge, fünf Bündchenarten, Bandspitze oder Sternspitze mit einstellbaren Abnahmen
- Farbe je Bauteil, Aufbau-Regler Reihe für Reihe, berechnete Anleitung

Vorgegeben sind nur ein senkrechtes Bein, ein waagerechter Fuß und ein Boden unter der Sohle. Fußform, Garnstärke und Reibung werden nicht simuliert.

## Starten

`index.html` im Browser öffnen. Kein Build, keine Installation. Fotos werden nur lokal im Browser verarbeitet. Die Schrift kommt von Google Fonts, der PDF-Baustein jsPDF 2.5.1 von cdnjs.

Als Webseite: im Repo unter Settings > Pages den Branch `main` und den Ordner `/ (root)` wählen.

## Wie die Anleitung berechnet wird

Der Schnitt ist ein gerader Pullover mit überschnittenen Schultern, in flachen Teilen von unten nach oben gestrickt. Er folgt keiner bestimmten veröffentlichten Anleitung. Die Rechnung steht in der Funktion `plan()`.

| Maß | Annahme |
| --- | --- |
| Breite je Teil | (Brustumfang + Zugabe) / 2, Zugabe 10 cm (normal), 14 cm (kurz) oder 22 cm (oversize) |
| Armausschnitt | Brustumfang / 10 + 11 cm, kurz + 1 cm, oversize + 3 cm |
| Halsausschnitt | 19 cm breit, vorn etwa 7,5 cm tief |
| Ärmellänge | Nackenmitte bis Handgelenk minus halbe Pulloverbreite, mindestens 30 cm |
| Bündchen | 6 cm, 2 rechts 2 links, am Ärmel 19 cm breit |
| Garnbedarf | Garn pro Masche = 4,2 × Maschenbreite, plus 15 % |

## Stand

Die Anleitung ist berechnet, aber noch nicht nachgestrickt. Die Falten im 3D-Modell sind modelliert und keine Stoffsimulation; der 3D-Pullover ändert seine Form nicht mit den eingegebenen Körpermaßen.

Entstanden mit Claude.
