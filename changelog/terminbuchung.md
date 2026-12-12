# Terminbuchung: Was ist neu?

Die Terminbuchung (`nordwerk/contao-booking-bundle`) ist Open Source (MIT). Quellcode: [studio-nordwerk/contao-booking-bundle](https://github.com/studio-nordwerk/contao-booking-bundle).

## 0.2.0 vom 12. Dezember 2026

Optionale Personen- und Mitarbeiterverwaltung. Ohne zugewiesene Personen bleibt alles wie in 0.1.

- Personen unter Terminbuchung → Personen: Name, Funktion, E-Mail, optionales Bild, eigene Zeitfenster je Wochentag (sonst gelten die der Terminart) und eigene Kalender-Abos
- Terminarten mit zugewiesenen Personen und drei Arten der Auswahl auf der Website: Person wählbar oder „Nächste freie Person“, Person muss gewählt werden, oder automatisch eine freie Person
- Mit mehreren Personen lassen sich Termine parallel buchen. Eine Person ist über alle Terminarten hinweg belegt, gleichzeitige Buchungen derselben Zeit sind ausgeschlossen
- Inhaltselement „Terminbuchung“: optional eine feste Person, etwa auf einer Mitarbeiter-Seite
- Mails, Kalendereintrag (ICS) und Webhooks nennen die Person, Buchungs- und Absagemeldungen gehen an ihre E-Mail
- Kontraste nach WCAG 2.2 AA: Feldrahmen mit 3:1, sichtbarer Fokus, Ruhetage im Kalender lesbar

Nach dem Update im Contao Manager die Datenbank aktualisieren und den Prod-Cache leeren.

## 0.1.0 vom 16. November 2026

Erste Version der Terminbuchung für Contao 5.7.

- Terminarten mit Dauer, Puffer, Vorlauf, Zeitraum, Zeitzone und Zeitfenstern je Wochentag
- Inhaltselement „Terminbuchung“: Monatskalender, Uhrzeiten, Formular, sofort gebucht
- Bestätigung mit Kalendereintrag (ICS) und Absage-Link, Meldung an den Betrieb
- Belegte Zeiten aus Kalender-Abos (Outlook, Google, iCloud)
- Signierte Webhooks bei „gebucht“ und „abgesagt“ mit Wiederholung und Protokoll
- Kontaktdaten werden nach der eingestellten Frist entfernt

Einwilligungstext, Mailtexte und Datenschutzhinweise sind Vorschläge und vor dem Einsatz zu prüfen.
