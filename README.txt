My Personal Style Studio 4.4.1 – Styling & Planner Refinement
Update für GitHub Pages auf Basis von Version 4.4.

SICHER INSTALLIEREN (iPhone / iPad)
1. In der bisherigen App Einstellungen > Export JSON. Private Sicherung in Dateien aufbewahren. Nicht auf GitHub hochladen.
2. ZIP in der Dateien-App antippen und entpacken.
3. Im bestehenden GitHub-Repository denselben Branch und dieselbe Verzeichnisebene verwenden: Add file > Upload files. Alle 6 Dateien ersetzen: index.html, sw.js, manifest.webmanifest, icon-192.png, icon-512.png, README.txt.
4. Commit changes bestätigen und warten, bis Pages die Dateien veröffentlicht.
5. Bisherige Webadresse in Safari aktualisieren, Home-Bildschirm-App schließen und erneut öffnen. Die Überschrift muss 4.4.1 anzeigen. Keine Browserdaten löschen.
6. Kleidungsstücke, Originalfotos, Stilprofil, Galerie, vorhandene Wochenplanung und Bewertungen kontrollieren. Die bestehende IndexedDB wird weiterverwendet. Nur wenn Daten fehlen, die private JSON-Sicherung importieren (Import ersetzt den aktuellen Bestand).

NEU IN 4.4.1
• Bewertungen sind umkehrbar und können in Generator, Galerie und Analyse abgegeben bzw. geändert werden. Gründe: Gesamtlook, einzelne Stücke, Farbe, Schnitt, Ausschnitt; optionale Notiz. Bei einem spezifischen Grund die betreffenden Teile auswählen. Die Zuordnung von Merkmalen beruht auf den verfügbaren Textdaten. Eine negative Kombination sperrt nicht automatisch ihre Einzelteile. Alte Bewertungen bleiben als bisherige zusammengefasste Lernwerte erhalten; frühere Einzelgründe lassen sich nicht rekonstruieren. Der Lernschalter wirkt weiterhin.
• Temperaturregeln: kurze Röcke bei höchstens 5 °C nicht automatisch auswählen, geeignete Schuhe und wärmere Lagen bevorzugen. Hauben/Handschuhe bei Kälte, bei festlichen oder beruflichen Anlässen keine ausdrücklich sportlichen bzw. Arbeitshauben. Materialstärke, Wärme und Komfort sind beim Tragen zu prüfen. Steirische Akzente können statt Bluse auch über eine tatsächlich vorhandene regionale Weste entstehen; bei fehlenden passenden Teilen nur angelehnter Look.
• Generator und Galerie zeigen Basislook und äußere Schichten separat. Schuhe bleiben im Basislook, Schal/Tuch wird als Übergangs-/Außenteil gruppiert. Empfehlungen sind kürzer; vorhandene Stylingdaten werden genutzt, keine neue Foto-KI.
• Analyse: Kategorie-Balken, Originalfotos, Sortierung/Auswahl nach gespeicherten Outfits, protokollierten Tragetagen oder nicht gespeicherten Teilen; „mehrfach kombiniert“ erst ab zwei Outfits. Entdecken aus verschiedenen Kategorien.
• Planer: deutsche Wochentage, visuelle Tageskarten, Vorschau je Tag bearbeiten, Temperatur/Stil/Anlass anpassen, einzelne Teile tauschen und fixieren, Tag neu kombinieren, geeignete Galerie-Favoriten übernehmen. Vorhandene Tage werden beim automatischen Wochenvorschlag nicht überschrieben; Bearbeitung ist ausdrücklich möglich. Wiederholungen: ausgewogen, möglichst abwechslungsreich oder kompakt reisen. Wiederverwendung ist eine Präferenz, keine Garantie; verfügbare und geeignete Teile begrenzen die Auswahl.
• Packliste: nach Kategorie gruppiert, eindeutige ID, Name, Farbe, Foto, Anzahl geplanter Tage, optionaler Zeitraum, Fortschrittsanzeige und gespeicherte Häkchen pro Zeitraum. Ein Kleidungsstück wird pro Zeitraum nur einmal gezählt. Häkchen können für den jeweiligen Zeitraum zurückgesetzt werden.
• Galerie: übersichtliche Filter, Innen-/Außenansicht der Originalteile, Navigation zwischen den gefilterten Outfits. Bestehende Originale, Anprobe, Vergleich, mehrere Fotos, Vergrößern, Ersetzen/Löschen, Collage, Bildanweisung, Favoriten und Heute getragen bleiben erhalten.
• Keine API, keine zusätzlichen Kosten, keine externen Stylingdienste. Wetterwünsche manuell. KI-Anproben weiterhin separat in ChatGPT erstellen und importieren; keine exakte Passformprüfung. Offline-Code in Service Worker v441; erste erfolgreiche Online-Aktualisierung erforderlich.

PRAXISTEST NACH DER INSTALLATION
1. Datenbestand (zuletzt 301 Teile), Galerie, alte Bewertungen und die vorhandenen sieben Plantage kontrollieren.
2. Chocolate Luxury / Alltag / 5 oder 10 °C: Vorschläge vergleichen, einen Look bewerten und anschließend die Bewertung korrigieren. Analyse prüfen.
3. Steirisch / Festlich / 5 °C: regionalen Akzent und passende Winteraccessoires prüfen.
4. Planer: freien oder bestehenden Tag bearbeiten, ein Teil fixieren, neu kombinieren, speichern. Vorhandene Tage beim Wochenvorschlag unverändert lassen. Packliste Zeitraum setzen und Häkchen setzen; neu starten und kontrollieren.
5. Galerie: Filter, Originale, Anprobe, Vergleich und Navigation testen.
6. Nach erfolgreicher Online-Aktualisierung Flugmodus einschalten (WLAN ebenfalls aus), erneut öffnen und Generator / Planer testen. Anschließend Sicherung exportieren.
