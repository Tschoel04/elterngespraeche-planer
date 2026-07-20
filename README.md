# Elterngesprächs-Planer

Weist Schülerinnen und Schülern automatisch Gesprächstermine zu, basierend auf
den von den Eltern angekreuzten Wunsch-Zeitfenstern.

**App online:** https://tschoel04.github.io/elterngespraeche-planer/

Alle Daten (Termine, SuS, Verfügbarkeiten, Brieftexte) bleiben ausschliesslich
lokal im Browser gespeichert (`localStorage`) – es gibt keinen Server-Teil,
der Daten empfängt oder speichert.

## Funktionen

- Termine erfassen (Datum, Uhrzeit in 15-Min-Schritten, Dauer)
- SuS erfassen und Verfügbarkeit in einer Matrix ankreuzen
- Merkblatt für Eltern zum Ankreuzen drucken
- Automatische Terminzuteilung (Min-Cost-Max-Flow-Matching):
  möglichst viele SuS bekommen einen angekreuzten Termin, möglichst wenige
  Tage und Lücken für die Lehrperson
- Termin-Bestätigungen pro Kind und Übersichtsplan für die Lehrperson drucken
- Brieftexte direkt im Druck-Layout bearbeitbar ("Vorlage bearbeiten")
- Daten-Export/Import (JSON) zum Sichern oder Übertragen zwischen Geräten

## Lokal nutzen

`index.html` funktioniert auch offline – einfach herunterladen und im
Browser öffnen (Doppelklick).
