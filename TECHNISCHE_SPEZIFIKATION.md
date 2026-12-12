# Technische Spezifikation – Mein Tageskompass

## Ziel
Reizarme, lokal laufende PWA zur täglichen Erfassung von Symptomen und Selbstfürsorge auf iPhone/iOS Safari.

## UX-Prinzipien
- Hintergrund #0F1115, Karten #1A1D24, Symptom-Terrakotta, Erholungs-Salbei, aktive Reize in gedämpftem Blau.
- Keine Animationen, Audioeffekte, Blinkeffekte, Gamification oder 0–10-Skalen.
- Mindesthöhe der Touch-Ziele 48 px; Eingabefelder mindestens 16 px.
- Safe-Area-Insets oben und unten; feste Daumennavigation unten.
- Favoriten sofort sichtbar; weitere Symptome einklappbar.

## Datenmodell (Version 1)
`{ version: 1, days: { "YYYY-MM-DD": { slots: [{ symptoms: string[], activities: string[], napDuration: string } x 8], morning: object, daily: object, notes: string } } }`

## Zeitlogik
Slots: 06–08, 08–10, 10–12, 12–14, 14–16, 16–18, 18–20, 20–22. Der aktuelle Slot wird beim Start vorselektiert. Außerhalb der Kernzeit werden die Rand-Slots vorausgewählt. Jeder Tag und Slot ist nachträglich editierbar.

## Kennzahlen
- Pro Symptom und Tag: Anzahl der Slots mit aktivem Symptom (0–8).
- Gesamt-Score: Summe sämtlicher Symptom-Slot-Einträge.
- Ein Symptom kann pro Slot nur einmal zählen.
- Aktivitäten werden getrennt erfasst; Nap-Dauer ist Metadatum.

## Bereiche
1. Heute: Datum, Morgen-Check, Slotwahl, Symptome, Aktivitäten, Tages-Check, Notizen, Tages-Scores.
2. Verlauf: 7/14/30 Tage, Gesamt- oder Einzelsymptomkurve, Aktivitätsmarker, Tageszeitprofil.
3. Tabelle: chronologische Tageskarten, CSV, JSON-Import/-Export, Druckansicht.

## Persistenz und Datenschutz
- Speicherung nach jeder Änderung in localStorage.
- Keine Netzwerkübertragung, kein Tracking, keine externen Analysebibliotheken.
- JSON-Backup mit Formatversion und Importprüfung.
- Lokale Browserdaten können durch iOS gelöscht werden; regelmäßige manuelle Backups erforderlich.
- Die App verspricht keine automatische iCloud-Synchronisierung.

## PWA
Manifest, Apple-Web-App-Metadaten, Touch-Icons, Service Worker für App-Shell-Caching und Offline-Start. HTTPS für Installation/Service Worker erforderlich.

## Medizinische Einordnung
Die App ist ein persönliches Dokumentationswerkzeug. Diagramme beschreiben zeitliche Zusammenhänge und stellen keine medizinische Diagnose oder Kausalitätsbehauptung dar.


## Ergänzung: Backup-Nachholmechanismus
- `tageskompass.backup.confirmedDate.v1` speichert das Datum der letzten bestätigten Ablage.
- Beim App-Start wird geprüft, ob für heute eine Sicherung bestätigt wurde.
- Fehlt die Bestätigung, erscheint im Bereich „Heute“ eine dezente Nachholkarte.
- Dateiname: `Tageskompass-Backup-YYYY-MM-DD.json`.
- Nach manueller Ablage in iCloud Drive bestätigt der Nutzer die Sicherung in der App.
- Eine iOS-PWA kann nicht zuverlässig im Hintergrund starten, ohne Nutzerinteraktion in iCloud Drive schreiben oder die erfolgreiche Ablage selbst verifizieren.


## Mehrsprachiger Arztbericht
Sprachauswahl: Deutsch, Englisch und Norwegisch (Bokmål). Persönliche Notizen und Berichtstexte werden bei Auswahl einer Fremdsprache über die MyMemory-Übersetzungs-API übertragen und übersetzt. Die lokale Datenhaltung und Originaleinträge bleiben unverändert. Die Übersetzungsfunktion benötigt Internetzugang; die Übersetzungsqualität ist vor ärztlicher Verwendung zu prüfen.
