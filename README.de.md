![ParrotPlot – Zeichnen mit dem 3D-Drucker](assets/ParrotPlot.png)

# ParrotPlot

[English](README.md) · [Beispielzeichnung](examples/Alpine-Sun.svg) · [Änderungen](CHANGELOG.md) · [Nutzungsbedingungen](LICENSE.txt)

Mit ParrotPlot wird ein 3D-Drucker mit Stifthalter zum Zeichenplotter. Importiere eine Grafik, ein Foto oder Text, lege die Maße in Millimetern fest und prüfe die Stiftwege vor dem G-Code-Export. Die Anwendung läuft auch offline im Browser. Du kannst zwischen Deutsch und Englisch wechseln.

**Entwicklung mit KI.** ChatGPT hat beim Erstellen und Überarbeiten des Codes und der Dokumentation geholfen. ParrotPlot verarbeitet deine Dateien lokal. Du brauchst dafür weder ein KI-Konto noch einen API-Schlüssel.

## In wenigen Minuten ausprobieren

1. **Öffnen.** Nutze die Website im Bereich **About**, falls dort eine verlinkt ist. Für die Offline-Version wähle auf GitHub **Code → Download ZIP**, entpacke das Archiv und öffne `index.html` in einem aktuellen Desktop-Browser. Du musst nichts installieren.
2. **Motiv wählen.** Spiele die eingebaute Bergdemo ab oder ziehe [Alpine Sun](examples/Alpine-Sun.svg) aus dem entpackten Beispielordner auf die Arbeitsfläche.
3. **Maße prüfen.** Stelle bei gesperrtem Seitenverhältnis die Breite auf **160 mm**. Die Zeichenfläche ist einschließlich der freien Ränder **160 × 100 mm** groß. Bei 80 mm Breite halbiert sich die gesamte Seite.
4. **Stiftwechsel ausprobieren.** Weise der Sonne einen orangefarbenen Stift und den Bergen einen dunklen Stift zu. Wähle unter **Reihenfolge & Pausen** die Pause nach Stift / Farbe. Ziehe den Regler der Wegvorschau über die Pause und beobachte, welche Linien noch fehlen.
5. **Projekt sichern.** Speichere unter **Datei** das Projekt mit seinen bearbeitbaren Ebenen und Einstellungen. Mit dem SVG-Export kannst du die Zeichnung in einem anderen Programm weiterverwenden.

## Funktionen

| Aufgabe | Werkzeuge |
| --- | --- |
| Seite einrichten | Ebenen gemeinsam auswählen, verschieben, ausrichten, drehen, spiegeln und sperren. Papierformat, Farbe, Rand und Beschnitt einstellen. |
| Linien gestalten | Einlinienschrift zeichnet Buchstaben ohne doppelte Kontur. Flächen lassen sich mit Schraffuren, konzentrischen Linien, Wellen, Zickzack oder zufälligen Linien füllen. |
| Fotos umwandeln | Bild zuschneiden, Tonwerte anpassen und Konturen, Punkte, durchgehende Linien oder Skizzen vergleichen. Einstellungen später ändern oder als Vorlage speichern. |
| Auftrag planen | Stiftfarben, Strichstärken und XYZ-Versatz einstellen. Fahrwege und geschätzte Plotdauer prüfen. Pausen nach Farbe oder Ebene setzen. |
| Drucker auswählen | Profile für ausgewählte Modelle von Bambu Lab, Creality und Prusa verwenden oder eigene Profile anlegen. Den G-Code überträgst du selbst zum Drucker. |

## Dateiformate

| Eingabe | Hinweise |
| --- | --- |
| SVG, SVGZ | Die gesamte Zeichenfläche bleibt erhalten. Texte zuvor in Pfade umwandeln. Komplexe Masken, Beschnitt und eingebettete Rastereffekte gegebenenfalls vereinfachen. |
| PDF, PDF-kompatible AI | Seite wählen und unterstützte Vektorpfade übernehmen. Komplexe Seiten können über den Bildkonverter verarbeitet werden. |
| DXF, HPGL, PLT, HPG | Auswahl an 2D-Elementen und Stiftbefehlen. Maßeinheit und Geometrie nach dem Import prüfen. DWG vorher in DXF umwandeln. |
| PNG, JPEG, WebP, GIF, BMP, AVIF, ICO, TIFF, HEIC / HEIF | Bild in Pfade umwandeln. Die Unterstützung hängt von Browser und Kodierung ab. |
| SVG-Schriften, TTF, OTF | SVG-Schriften können echte Einlinienpfade enthalten. TTF und OTF werden als Konturen importiert. |

**Ausgabe** umfasst G-Code, SVG und bearbeitbare Projekte (`.parrotplot` oder JSON). Der HTML-Download enthält die Anwendung. Speichere dein Projekt zusätzlich.

## Vor dem ersten Plot

> **Die Vorschau erkennt keine Kollisionen.** Druckerprofile sind Ausgangswerte. Das Verhalten der jeweiligen Hardware und Firmware ist nicht für jede Kombination geprüft. ParrotPlot erzeugt Dateien und kann den Drucker nicht anhalten.

- Prüfe Druckerprofil, Firmware, Verfahrgrenzen, Stiftversatz sowie den Platz für Halterung und Papierklammern. Kontrolliere die Befehle für Start, Pausen und Ende.
- Starte die integrierte X2D-Bettvermessung ohne eingesetzten Stift und mit freier Platte. Prüfe, ob deine Firmware die Montagepause ausführt. Befestige Papier und Stift erst in der Pause, wenn die Maschine stillsteht und sicher berührt werden kann.
- Prüfe zuerst die Freigängigkeit mit einer beaufsichtigten Rahmenfahrt, danach die Stifthöhe. Brich bei unerwarteten Bewegungen ab. Lass den Plotter nicht unbeaufsichtigt laufen.

## Lokale Daten

Bildumwandlung und Wegplanung laufen im Browser. Die Anwendung lädt Zeichnungen nicht zu einem Verarbeitungsdienst hoch. Beim Aufruf der Website erhält der Webhost die üblichen Seitenanfragen. Automatische Sicherungen hängen vom Browser und der Webadresse ab. Speichere dein Projekt vor einem Adress- oder Gerätewechsel und vor dem Löschen der Browserdaten. Projekte können Bilder und importierte Schriften enthalten.

## Weitergabe

ParrotPlot ist unabhängig von den Druckerherstellern. Alle dürfen diese Ausgabe kostenlos nutzen, kopieren und weitergeben, auch gewerblich. Beachte die [Nutzungsbedingungen](LICENSE.txt) und [Drittanbieterhinweise](THIRD_PARTY_NOTICES.txt).

Für eine eigene Website lege [index.html](index.html) und das [Quellpaket der Bilddecoder](ParrotPlot_Image_Decoder_Sources.zip) ins gleiche Verzeichnis. Das Quellpaket gehört zur Weitergabe. Zum Zeichnen musst du es nicht entpacken.

Ein Problem gefunden? [Hinweise für Fehlerberichte](SUPPORT.md).
