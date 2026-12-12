# Mein Tageskompass – iPhone-PWA

## Inhalt
- `index.html`: vollständige lokale Single-Page-App
- `manifest.json`: PWA-Metadaten
- `sw.js`: Offline-App-Shell
- `icon-192.png`, `icon-512.png`: App-Symbole

## Lokal testen
Die Dateien müssen über einen Webserver mit HTTPS (oder `localhost`) ausgeliefert werden. Ein direktes Öffnen von `index.html` über `file://` unterstützt Service Worker und PWA-Installation nicht zuverlässig.

## Auf dem iPhone installieren
1. Projekt auf einen HTTPS-Webhost laden (z. B. einen eigenen Webspace).
2. URL in Safari auf dem iPhone öffnen.
3. Teilen-Menü → „Zum Home-Bildschirm“.
4. Falls angeboten, „Als Web-App öffnen“ aktivieren und hinzufügen.

## Datenschutz & Backups
- Tagesdaten werden im `localStorage` dieses Browsers gespeichert.
- Es gibt keine Konten, Server-Synchronisierung, Analytics oder externen Bibliotheken.
- JSON-Export regelmäßig in „Dateien“ oder iCloud Drive sichern.
- Ein JSON-Import ersetzt die lokalen Daten nach Bestätigung. Vorher ein Backup exportieren.
- iOS kann Website-Daten bei Speicherbereinigung oder manuellem Löschen entfernen. Eine automatische iCloud-Sicherung wird nicht zugesichert.

## Technische Hinweise
- Die acht Slots laufen von 06:00 bis 22:00 Uhr.
- Vor 06:00 wird Slot 06–08 Uhr, ab 22:00 Slot 20–22 Uhr vorausgewählt.
- Symptome zählen je Slot maximal einmal; Gesamt-Score ist die Summe aller Symptom-Slot-Einträge.
- Die Verlaufsansicht stellt Tageswerte und Aktivitätsanzahlen dar. Korrelationen sind keine medizinischen Kausalitätsnachweise.
- Die Druckansicht ist über das Teilen-/Drucken-Menü des Browsers als PDF speicherbar, abhängig von iOS-Version und Browserverhalten.

## Vor produktivem Einsatz prüfen
- PWA-Installation auf dem konkreten iOS-Gerät
- Offline-Start nach einmaligem Laden
- CSV-Öffnung in Numbers
- JSON-Export, Datenlöschung in Testprofil und JSON-Wiederherstellung
- Druck-/PDF-Ansicht
- Backup-Routine vor iOS-Updates oder Gerätewechsel


## Tägliche JSON-Sicherung – Nachholen beim nächsten Öffnen
- Beim Öffnen erscheint ein Hinweis, wenn für heute noch kein Backup als abgelegt bestätigt wurde.
- Der Export erzeugt `Tageskompass-Backup-YYYY-MM-DD.json`.
- Auf dem iPhone die Datei in „Dateien → iCloud Drive → Tageskompass-Backups“ ablegen.
- Danach in der App unter „Tabelle“ „Ich habe das Backup in Dateien abgelegt“ betätigen.
- Die App kann nicht selbst prüfen, ob die Datei tatsächlich in iCloud Drive gespeichert wurde; die Bestätigung ist manuell.
- Der Nachholhinweis erscheint beim nächsten Öffnen. Die PWA läuft dafür nicht im Hintergrund.


## Mehrsprachiger Arztbericht
Im Bereich „Tabelle & Export“ kann der Arztbericht auf Deutsch, Englisch oder Norwegisch (Bokmål) erstellt werden. Für Englisch und Norwegisch werden die Berichtstexte einschließlich persönlicher Notizen über die MyMemory-Übersetzungs-API online übersetzt. Dabei werden die zu übersetzenden Texte an MyMemory übermittelt; eine Internetverbindung ist erforderlich. Die Originaleinträge auf dem Gerät werden nicht verändert. Übersetzungen können Fehler enthalten und sollten vor einer medizinischen Verwendung geprüft werden.
