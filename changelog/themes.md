# Shop-, Hofladen-, Seminar- und Studio-Theme: Was ist neu?

Seit dem 5. Oktober 2026 reicht eine ZIP je Theme: Du lädst nur dein Theme im Contao Manager hoch, die Theme-Basis holt der Manager selbst.

Hast du die Theme-Basis früher als eigene ZIP hochgeladen, lade sie bei Updates weiterhin zusammen mit dem Theme hoch. Du findest sie unter deinem persönlichen Download-Link mit dem Zusatz `contao-theme-base/latest.zip`. Die Hinweise „Theme-Basis und Theme zusammen hochladen“ in den Abschnitten unten gelten nur für diesen Fall.

## 0.7.2 vom 4. Dezember 2026

**Verbessert**
- Lesbar bei jeder Farbe: Die Theme-Basis leitet aus deiner Akzentfarbe eine Schriftfarbe ab, die auf allen Flächen der Seite den Kontrast nach WCAG 2.2 AA hält (4,5:1), auch beim Überfahren mit der Maus. Das betrifft zum Beispiel Rahmen-Buttons wie „In den Warenkorb“. Dunkle Flächen wie Kopf, Fuß und Bänder bekommen eigene Werte. Änderst du die Textfarbe oder rückst eine Fläche näher an die Schrift, rechnet das Theme Nebentext, Feldrahmen und Fokusring so nach, dass sie lesbar bleiben. Das Theme-Formular lehnt deshalb keine Farbe ab. Auch alle 19 Stile halten jetzt beim Nebentext auf Kacheln 4,5:1, vorher lagen 14 darunter.
- Hofladen: Hinter dem Text im Hero liegt ein dunkler Verlauf, sodass er auf jedem Foto lesbar bleibt, auch auf hellem Himmel. Fokusring, Handschrift-Grün und Nebentext sind etwas dunkler, und die Kontakt-Box bleibt bei jeder Akzentfarbe lesbar.
- Studio: Eingabefelder haben einen sichtbaren Rahmen und beim Anklicken oder mit der Tab-Taste einen deutlichen Fokus. Nebentext ist etwas dunkler. Mit der Terminbuchung 0.2.0 sind auch die Ruhetage im Kalender gut lesbar.
- Demos: Shop- und Hofladen-Demo legen Schlagwörter an und zeigen den Filter an der Produktliste. Die Seminar-Demo zeigt Seminar-Kategorien mit Filter auf der Terminseite. Das braucht Mini-Shop 0.7.3 bzw. Seminare 0.4.2, mit älteren Versionen importiert die Demo wie bisher.

**Nach dem Update:** Lade dein Theme 0.7.2 im Contao Manager hoch, die Theme-Basis 0.7.2 holt der Manager selbst. Für das Hofladen-Theme lädst du am besten das Shop-Theme 0.7.2 im selben Durchgang hoch. Aktualisiere Mini-Shop (0.7.3), Seminare (0.4.2) und Widerrufsbutton (1.2.3) gleich mit, dann sind auch deren Buttons und Felder angepasst. Eine Datenbankänderung gibt es nicht. Danach den Prod-Cache leeren. Deine Farben und Einstellungen bleiben, wie sie sind.

## 0.7.1 vom 16. November 2026

**Neu**
- Studio-Theme für Selbstständige, die Termine online annehmen: eine ruhige Website mit Startseite, Arbeiten, Leistungen, Über mich, Termin buchen und Kontakt. Unter Layout → Theme einrichten legt es die Demo „Studio Halm“ an, samt Terminart „Erstgespräch“, Projekten als Nachrichtenarchiv mit eigener Detailseite und markierten Platzhaltern für die Rechtstexte. Die Buchung ist im Theme durchgestaltet: Monatskalender, Uhrzeiten, Formular und Bestätigung, auch auf dem Telefon.
- Das Studio-Theme baut auf der kostenlosen [Terminbuchung für Contao](https://www.nordwerk.studio/oss/contao-terminbuchung) auf (`nordwerk/contao-booking-bundle`, MIT). Der Contao Manager holt sie beim Hochladen des Themes selbst, ebenso die Theme-Basis.
- Auch das Studio-Theme hat die Stile aus 0.7.0: Stil, Farbwelt, Schrift und Form im Theme-Formular und die Stil-Vorschau für Besucher.
- Kursive Akzente in Überschriften des Studio-Themes: `{{nw_italic::…}}` im Feld Überschrift, ohne HTML.

**Nach dem Update:** Theme-Basis, Shop-, Hofladen- und Seminar-Theme ändern sich nur in der Versionsnummer; ein Update ist nicht nötig. Für das Studio-Theme lädst du nur seine ZIP im Contao Manager hoch, vorher das Contao-Paket Nachrichten installieren. Danach die Datenbank aktualisieren.

## 0.7.0 vom 16. November 2026

**Neu**
- Stile für Shop- und Seminar-Theme: Im Theme-Formular gibt es den neuen Abschnitt mit den Feldern „Stil“, „Farbwelt“, „Schrift“ und „Form“. Ein Stil ist eine fertige Gestaltung als Startpunkt, 19 stehen zur Wahl, von „Salbei ruhig“ bis „Nacht gold“. Er füllt Farben, Schrift und Form aus; danach bleibt jedes Feld einzeln änderbar.
- Frei mischen: Statt eines ganzen Stils wählst du Farbwelt, Schrift und Form getrennt, aus 11 Farbwelten, 6 Schriften und 4 Formen. Die Farbwelt bringt auch Fehler-, Erfolgs- und Fokusfarben mit. Die Schrift bringt die Größen mit, die zu ihr passen. Die Form ändert Ecken, Buttons und Schatten; Abstände und Seitenbreite bleiben, wie sie sind.
- Alle Schriften der Stile liegen auf deinem Server (SIL Open Font License). Es wird nichts von fremden Servern geladen.
- „Stil-Vorschau für Besucher“: Ein Schalter im Theme-Formular blendet auf der Website einen Umschalter ein, mit dem man acht Stile und alle Mischungen aus Farbwelt, Schrift und Form mit den eigenen Inhalten ausprobiert. Die Auswahl gilt nur im eigenen Browser und ändert nichts an der Website. Gedacht für Demo-Seiten und die Abstimmung mit Kundinnen und Kunden; vor dem Start ausschalten. Eine Mischung lässt sich als Link weitergeben, zum Beispiel `?farbe=salbei&schrift=rund&form=weich`.

**Verbessert**
- Shop-, Seminar- und Theme-Basis-Stylesheets nehmen Farben, Schriften, Rundungen und Abstände jetzt durchgehend aus CSS-Variablen. Ohne gewählten Stil sieht deine Website genauso aus wie vorher; wir haben das Seite für Seite im Bildvergleich geprüft.

**Nach dem Update:** Lade dein Theme 0.7.0 im Contao Manager hoch; die Theme-Basis 0.7.0 holt der Manager selbst. Danach die Datenbank aktualisieren (es kommen fünf Felder am Theme dazu) und den Prod-Cache leeren. Du musst nichts einstellen: Ohne Auswahl bleibt die Gestaltung deines Themes. Das Hofladen-Theme hat bewusst keine Stil-Auswahl, weil seine Gestaltung fest zum Hofladen gehört; es ändert sich nur in der Versionsnummer und verlangt das Shop-Theme 0.7.0, lade also beide im selben Durchgang hoch.

**Templates geändert:** `_nw_design_variables`. Neu: `_nw_style_preview` und `_nw_style_preview_head` (Umschalter der Stil-Vorschau). Hast du `_nw_design_variables` im Template Studio überschrieben, vergleiche deine Fassung mit dem neuen Original, sonst greifen die Stile nicht.

## 0.6.3 vom 11. November 2026

**Verbessert**
- Seminar-Theme, Demo-Import: Die Weiterbildung „Seifenhandwerk für Kursleiterinnen“ dauert jetzt zwei Tage, so zeigt die Demo auch den Tagesplan. Außerdem trägt der Import „Lernraum Mira“ als Absender der Seminar-Mails ein, mit Du-Anrede wie auf der Website.

**Nach dem Update:** Das Seminar-Theme 0.6.3 ändert nur den Demo-Import. Bereits angelegte Seiten und Termine bleiben unverändert, ein Update ist also nur für neue Demo-Importe nötig. Theme-Basis, Shop- und Hofladen-Theme ändern sich nur in der Versionsnummer.

## 0.6.2 vom 11. November 2026

**Verbessert**
- Das Seminar-Theme passt zu Seminare 0.4.0 mit Gutscheinen und Rechnungen. Das Gutscheinfeld erscheint im Buchungsformular des Themes, sobald ein passender Gutschein aktiv ist, die Rechnungsanschrift, sobald du Rechnungen eingeschaltet hast.

**Nach dem Update:** Für Seminare 0.4.0 lädst du Seminar 0.4.0 und das Seminar-Theme 0.6.2 im selben Durchgang hoch, danach die Datenbank aktualisieren und den Prod-Cache leeren. Theme-Basis, Shop- und Hofladen-Theme ändern sich nur in der Versionsnummer; ein Update ist nicht nötig.

## 0.6.1 vom 4. November 2026

**Neu**
- Hofladen-Theme für Höfe und Direktvermarkter: Die Kundschaft bestellt online vor und holt im Hofladen ab, auf Wunsch mit Bezahlung vor Ort. Es baut auf dem Shop-Theme und dem Mini-Shop auf. Unter Layout → Theme einrichten legt es die Demo „Hof Muster“ an: Startseite mit Hofterminen, häufigen Fragen und Kundenstimmen, Vorbestellen mit zwei Kategorien, Über den Hof, Kontakt, Warenkorb, Kasse und markierte Platzhalter für die Rechtstexte. Frische Produkte der Demo tragen den Ausschluss vom Widerrufsrecht für schnell verderbliche Ware.
- Zweifarbige Überschriften im Hofladen-Theme: `{{nw_accent::…}}` setzt eine grüne Handschrift-Zeile, `{{nw_eyebrow::…}}` eine kleine Zeile darüber. Beides schreibst du im Feld Überschrift, ohne HTML.
- Theme-Basis: neues Schriftpaar „Fraunces / Helvetica“ im Theme-Formular. Fraunces liegt auf deinem Server, Helvetica ist eine Systemschrift.

**Nach dem Update:** Shop- und Seminar-Theme ändern sich nur in der Versionsnummer; lade sie wie gewohnt hoch und leere im Contao Manager den Prod-Cache. Für das Hofladen-Theme lädst du das Shop-Theme 0.6.1 und das Hofladen-Theme 0.6.1 im selben Durchgang hoch, dazu Mini-Shop 0.7.2 oder neuer. Für Hoftermine und häufige Fragen vorher die Contao-Pakete Kalender und FAQ installieren. Danach die Datenbank aktualisieren.

## 0.6.0 vom 26. Oktober 2026

**Neu**
- Layout → Theme einrichten: ein eigener Menüpunkt für Theme-Basis, Shop- und Seminar-Theme. Er zeigt auf einer leeren Website die Willkommensfrage, importiert die Demo und listet vor einem Ersetzen auf, welche Datensätze überschrieben werden. Demo-Import und Ersetzen bleiben Administratoren vorbehalten, weil sie Seiten, Produkte und Einstellungen über alle Rechte hinweg schreiben. Jeder importierte Datensatz bekommt eine Version, nach einem Ersetzen ist der frühere Stand unter „Versionen“ wiederherstellbar. Das Modul hat ein eigenes Recht unter „Erlaubte Module“ in der Benutzergruppe.
- Die Assistenten „Shop einrichten“ und „Seminar einrichten“ sind wieder die unveränderten Assistenten der Pakete und laufen mit deren eigenen Rechten, auch für Nicht-Administratoren.
- Das Logo darf eine SVG-Datei sein und hat das Feld „Bildgröße des Logos“. Shop-Kategorien, Shop-Hero und Seminargalerie haben eine wählbare Bildgröße; ohne Auswahl gelten Standardgrößen des Themes.
- Neue Vorlage `nw_theme` für Seitenlayouts vom Typ „Twig-Layout mit Slots“. Das bisherige Demo-Layout bleibt klassisch; bestehende Layouts werden nicht umgestellt.
- Alle Frontend-Texte der Themes, ihre Backend-Beschriftungen und Fehlermeldungen gibt es auf Deutsch und Englisch.
- Seminar-Theme: Das Modul „Seminar: Termin und Buchung“ hat die Felder „Vorlage der Seminarbuchung“ und „Bildgröße“. Das versteckte Buchungselement unter dem Theme gibt es nicht mehr.

**Verbessert**
- Farben, Schriften und weitere Einstellungen des Theme-Formulars gelten für jedes Seitenlayout deines Themes, nicht mehr nur dort, wo das Kopfzeilen-Modul sitzt. Die Stylesheets des Themes sind versioniert und laden damit nach Updates neu. Sie stehen im Seitenkopf vor deinen „Externen Stylesheets“, deine eigenen Dateien haben also Vorrang.
- Das Feld „Zusätzliche head-Tags“ im Seitenlayout enthält keine Theme-Links mehr. Eigene Tags und das Favicon bleiben.
- Theme-Seiten werden beim Speichern des Theme-Formulars im Seitencache aktualisiert.
- Hero: Die gewählte Überschriftenebene wird ausgegeben. Ohne Überschrift erscheint keine mehr (der Demo-Text als Ersatz entfällt).
- Navigation: Eine im Navigationsmodul gewählte eigene Vorlage hat Vorrang vor der Vorlage des Themes.
- Seminar-Theme: Die Fußzeile baut wie beim Shop auf der gemeinsamen Fußzeile der Theme-Basis auf. Preis und Datum der Terminkarten folgen der Seitensprache.
- Die Terminseite mit Buchung wird nicht mehr von der Zwischenspeicherung ausgeschlossen; die Seminarbuchung steuert den Cache selbst.
- Das Seminar-Theme verlangt Contao 5.7.12 oder neuer, wie die übrigen Pakete.

**Entfernt**
- Die ungenutzten Felder „Zweites Bild“, „Zweite Überschrift“ und „Zweiter Text“ des Shop-Hero sind weg. Contao bietet bei der Datenbankaktualisierung an, die Spalten zu löschen; das ist optional.

**Templates geändert:** `nw_shop_header`, `nw_shop_footer`, `nw_shop_hero`, `nw_shop_categories`, `nw_theme_header`, `nw_theme_footer`, `nw_seminar_header`, `nw_seminar_footer`, `seminar_booking_nw`, `_event`. Neu als Twig-Fassung: `nav_nw`, `mod_nw_navigation`, `mod_faqpage_nw` und `event_nw_seminar` (die bisherigen HTML5-Dateien entfallen), dazu `_nw_design_variables` und das Layout `nw_theme`. Hast du eines davon im Template Studio überschrieben, vergleiche deine Fassung mit dem neuen Original. Eine bisherige HTML5-Überschreibung von `event_nw_seminar` funktioniert weiter. Bei `nav_nw`, `mod_nw_navigation` und `mod_faqpage_nw` prüfe bitte nach dem Update, ob deine Überschreibung noch greift.

**Nach dem Update:** Lade die Theme-Basis 0.6.0 zusammen mit deinem Theme hoch. Das Shop-Theme 0.6.0 braucht Mini-Shop 0.7 (und damit Payment 1.2.0, siehe Mini-Shop 0.7.0), das Seminar-Theme 0.6.0 braucht Seminar 0.3. Lade die passenden ZIPs im selben Durchgang hoch. Danach im Contao Manager die Datenbank aktualisieren und den Prod-Cache leeren. Die Migration entfernt die Theme-Stylesheet-Links aus dem Kopf deiner Layouts (die Theme-Basis lädt sie jetzt selbst), überträgt beim Seminar-Theme die Vorlage des versteckten Buchungselements ins Modul und löscht dieses Element samt verwaister Reste. Eigene Head-Tags und das Favicon bleiben. Hast du beim Widerrufsbutton die Grundgestaltung abgeschaltet, entfällt mit der Migration auch dessen Stylesheet im Layout-Kopf; die Widerrufsseite nutzt dann nur noch deine eigenen Styles. Du musst nichts neu einrichten, und Terminseiten unter `/termine/<alias>` behalten ihre Adresse.

**Neues Recht „Theme einrichten“:** Der Theme-Assistent war bisher nur Administratoren zugänglich, deshalb bekommt keine Gruppe das Recht automatisch. Sollen Redakteurinnen und Redakteure die Gestaltung ändern, hake „Theme einrichten“ in ihrer Benutzergruppe unter „Erlaubte Module“ an und gib unter „Erlaubte Felder“ die Gestaltungsfelder des Themes frei. Demo importieren und ersetzen können nur Administratoren; der Hinweis auf der Backend-Startseite erscheint deshalb nur ihnen. „Shop einrichten“ und „Seminar einrichten“ brauchen weiterhin ihr eigenes Modulrecht. Ein Ersetzen bleibt durch Bestätigung und die Sperre nach Bestellungen bzw. Buchungen geschützt.

## 0.5.7 vom 23. Oktober 2026

**Behoben**
- Der Contao Manager meldete bei einer frischen Installation „funktioniert nicht mit Contao 5.7.*“ und sperrte den Upload, obwohl die Pakete ab Contao 5.7.12 laufen. Theme-Basis, Shop-Theme und Seminar-Theme verlangen jetzt Contao 5.7 und schließen ältere Versionen als 5.7.12 auf anderem Weg aus; die Meldung erscheint nicht mehr. Bei älteren Paketversionen hilft: beim Contao-Paket über das Zahnrad die Versionsbedingung auf `~5.7.12` stellen.

**Nach dem Update:** Im Contao Manager den Prod-Cache leeren.

## 0.5.6 vom 23. Oktober 2026

**Neu**
- Shop-Theme: passt zum Mini-Shop 0.5 mit Produktarten. Die Demo-Produkte sind als „Kosmetik und Pflege“ angelegt.

**Nach dem Update:** Im Contao Manager den Prod-Cache leeren.

## 0.5.5 vom 14. Oktober 2026

**Behoben**
- Shop-Theme: Auf Unterseiten wie `/shop/lavendelseife` luden Stylesheets und Favicon nicht (404), weil das Demo-Layout sie ohne `/` am Anfang einband. Neue Demo-Importe verwenden absolute Pfade, bestehende Demo-Layouts korrigiert die Datenbankmigration.
- Shop-Theme: Demo-Produkte werden so gespeichert, dass der neue Kategorie-Filter des Mini-Shops 0.4.5 sie findet.

**Nach dem Update:** Im Contao Manager die Datenbank aktualisieren und den Prod-Cache leeren.

## 0.5.4 vom 5. Oktober 2026

**Verbessert**
- Shop-Hero: Das Bild hat jetzt die Contao-Auswahl „Bildgröße“. Ohne Angabe bleibt der bisherige Zuschnitt.
- Shop-Hero: Die Felder heißen „Ziel des ersten Buttons“ und „Ziel des zweiten Buttons“ und passen damit zu jeder Seite, nicht nur zu Shop und „Über uns“. Ohne eigenen Text trägt der erste Button den Namen der gewählten Seite.
- Abschnitte (Hero, Seitenkopf, Bild und Text, Person, Logos): mit dem Paket „Nordwerk Abschnitte“ 0.1.1 gibt es dort ebenfalls die Auswahl „Bildgröße“. Der Contao Manager holt es beim Update von selbst.

**Nach dem Update:** Im Contao Manager den Prod-Cache leeren.

## 0.5.3 vom 5. Oktober 2026

**Verbessert**
- Die Module und Elemente der Themes stehen dort, wo man sie in Contao sucht: Kopfzeile und Fußzeile beider Themes unter „Navigation“, Shop-Hero, Shop-Vorteile und Shop-Kategorien in der Gruppe „Mini-Shop“.
- Alle Theme-Module und Theme-Elemente haben jetzt den Bereich „Zugriffsschutz“, wie jedes Contao-Element.
- Shop-Theme: Im Modul „Kopfzeile“ zeigt das Feld „Mini-Warenkorb“ nur noch die Warenkorb-Module des eigenen Themes.
- Seminar-Theme: Im Modul „Termin und Buchung“ wählst du die Seminarbuchung aus einer Liste, statt eine ID einzutippen. Das Modul hat außerdem eine Template-Auswahl.

**Nach dem Update:** Im Contao Manager den Prod-Cache leeren. Am besten zusammen mit Mini-Shop 0.4.4 bzw. Seminare 0.2.3 aktualisieren, dann erscheinen auch deren Elemente in den neuen Gruppen.

## 0.5.2 vom 5. Oktober 2026

**Verbessert**
- Shop-Theme und Seminar-Theme verlangen jetzt mindestens die Theme-Basis 0.5.1. So kann kein Theme mehr mit einer älteren Basis laufen, in der der Link „Vertrag widerrufen“ und der Button der Kopfzeile noch fehlen.

**Nach dem Update:** Lade die Theme-Basis und dein Theme zusammen hoch und wende die Änderungen gemeinsam an. Danach den Prod-Cache leeren.

## 0.5.1 vom 4. Oktober 2026

**Verbessert**
- Kopfzeile und Fußzeile hängen nicht mehr an den Demo-Seiten: Das Logo führt zur ersten Seite deiner Website. Den hervorgehobenen Button der Kopfzeile stellst du im Modul „Kopfzeile“ ein (Ziel und Text); ohne Ziel erscheint kein Button.
- Shop-Theme: Im Modul „Fußzeile“ wählst du die Seite hinter dem Link „Vertrag widerrufen“. Der Wortlaut des Links bleibt fest.

**Nach dem Update:** Lade die Theme-Basis und dein Theme zusammen hoch, dann die Datenbank aktualisieren und den Prod-Cache leeren. Deine bisherigen Ziele (Termine-Button, Widerrufsseite) werden dabei übernommen.

## 0.5.0 vom 4. Oktober 2026

**Neu**
- Navigation mit Bordmitteln von Contao: Das Menü der Kopfzeile ist jetzt ein normales Modul „Navigationsmenü“, die beiden Spalten der Fußzeile sind Module „Individuelle Navigation“. Du findest sie unter Layout → Themes → Frontend-Module als „Hauptnavigation“, „Fußzeile: Seiten“ und „Fußzeile: Rechtliches“ und pflegst sie wie in jeder Contao-Website.
- Untermenüs: Erhöhst du im Modul „Hauptnavigation“ das Stoplevel, zeigt die Kopfzeile Unterseiten als Aufklappmenü, das Mobilmenü als eingerückte Liste.
- Weiterleitungsseiten (intern und extern) erscheinen jetzt im Menü.

**Verbessert**
- Die Module heißen wie die Layoutbereiche in Contao: „Kopfzeile“ und „Fußzeile“ statt „Kopf“ und „Fuß“. Das Feld im Theme heißt „Anordnung der Kopfzeile“.
- In den Modulen Kopfzeile und Fußzeile wählst du nur noch, welches Navigationsmodul erscheint. Die Felder „Startpunkt der Navigation“ und „Weitere Seiten“ entfallen.

**Nach dem Update:** Lade die Theme-Basis und dein Theme zusammen hoch, dann die Datenbank aktualisieren und den Prod-Cache leeren. Dabei entstehen die drei Navigationsmodule automatisch mit deinen bisherigen Links. Die Seitenspalte der Fußzeile ist danach eine feste Auswahl: Neue Seiten fügst du im Modul „Fußzeile: Seiten“ hinzu. Im Seminar-Theme heißt der Link „Alle Termine“ dort jetzt wie die Seite, also „Termine“.

## 0.4.0 vom 2. Oktober 2026

**Neu**
- Ein Assistent für den Start: Bei leerer Website fragt „Shop einrichten“ bzw. „Seminar einrichten“ zuerst, ob du mit einer fertigen Beispielseite oder ohne starten möchtest. Danach geht es direkt mit deinen eigenen Angaben weiter.
- Kopfbereich ohne Template-Änderung: Im Frontend-Modul „Kopf“ wählst du den Startpunkt der Navigation (Seiten blendest du wie gewohnt über „Im Menü verstecken“ aus) sowie Text und Ziel eines hervorgehobenen Buttons, oder blendest ihn aus.
- Die Buttons im großen Startbereich (Hero) haben eigene Texte, zum Beispiel „Zum Sortiment“ statt „Alle Produkte“.

**Verbessert**
- Die Navigation folgt jetzt der Website, auf der sie steht, auch wenn du die Demo-Seiten durch eigene ersetzt hast.

**Nach dem Update:** Lade die Theme-Basis und dein Theme zusammen hoch, dann die Datenbank aktualisieren (neue Felder) und den Prod-Cache leeren.

## 0.3.1 vom 2. Oktober 2026

**Verbessert**
- Frische Installation ohne Seiten: Die Contao-Startseite zeigt einen Hinweis mit dem Link „Demo-Seiten anlegen“, und „Shop einrichten“ bzw. „Seminar einrichten“ beginnt mit diesem Schritt. Ein Klick legt eine fertige Beispielseite an, beim Shop-Theme mit Startseite, Shop, Beispielprodukten und Kategorien, Warenkorb, Kasse und Rechtstext-Seiten. Danach passt du alles in Contao an oder löschst es. Sobald die Website Seiten hat, verschwindet der Hinweis.

**Nach dem Update:** Lade im Contao Manager beide ZIPs zusammen hoch, die Theme-Basis und dein Theme (Shop- oder Seminar-Theme), und wende die Änderungen gemeinsam an. Danach den Prod-Cache leeren.

## 0.3.0 vom 2. Oktober 2026

**Neu**
- Die Gestaltung pflegst du jetzt dort, wo man es in Contao erwartet: unter Layout → Themes → Theme bearbeiten, Bereich „Gestaltung“. Neu dazu: Seitenhintergrund, Textfarbe, zwei Flächenfarben, Ecken und Buttonform, jeweils mit Farbwähler. Leere Felder behalten die Vorgabe des Themes, und das Speichern warnt, wenn Text schlecht lesbar würde. Die Einrichtung verlinkt direkt dorthin.
- Fußzeile ohne Template-Änderung: Im Frontend-Modul „Fuß“ stellst du einen Freitext (z. B. Öffnungszeiten), die Spaltenüberschriften und zusätzliche Seiten ein. Der Demo-Hinweis ist ein Schalter und bei bestehenden Seiten aus.
- Gestaltungsvarianten für Artikel und Inhaltselemente: Hintergrund (Fläche 1, Fläche 2, Dunkel), Abstände, schmale Breite, zentriert, bei Produktlisten Hoch- oder Querformat und Karten mit Rahmen. Mit der kostenlosen Erweiterung „Component Style Manager“ als Auswahllisten, sonst über das Feld „CSS-Klasse“.
- Alle Theme-Elemente haben CSS-ID/Klasse und Template-Auswahl, wie Contao-Elemente.

**Behoben**
- Das Theme-Formular ließ sich nicht speichern, weil das Pflichtfeld „Autor“ leer war. Bestehende Themes bekommen den Eintrag beim Update automatisch.

**Nach dem Update:** Im Contao Manager die Datenbank aktualisieren und den Prod-Cache leeren. Für Mini-Shop-Nutzer zusammen mit Mini-Shop 0.4.2 aktualisieren.

## 0.2.1 vom 2. Oktober 2026

**Verbessert**
- Passt zu Mini-Shop 0.4: Das Shop-Theme erlaubt jetzt das Update, vorher hielt der Contao Manager den Mini-Shop auf 0.3 fest.
- In der Shop-Demo erscheint „Neu im Shop“ als Karussell zum Wischen, wenn der Mini-Shop 0.4 installiert ist.

## 0.2.0 vom 2. Oktober 2026

**Neu**
- Abschnitte für Inhaltsseiten: zwölf fertige Inhaltselemente (zum Beispiel für „Über uns“ oder Leistungen), die zur Gestaltung des Themes passen. Sie kommen aus unserem kostenlosen Abschnitte-Bundle, das automatisch mitinstalliert wird.

**Verbessert**
- Normale Contao-Inhaltselemente sehen im Theme stimmiger aus: ruhiger Abstand zwischen Texten, Bildunterschrift unter Videos, Code in einem Kasten.
- Menü und Bildergalerie schließen sich auf dem Handy über einen runden Schließen-Button, wie der Warenkorb.

## 0.1.0 vom 1. Oktober 2026

Erste Version.
- Shop-Theme mit der Demo „Seifenwerk“ und Seminar-Theme mit der Demo „Lernraum Mira“
- Logo, Farben und Schriften stellst du im Assistenten ein, mit Kontrollhinweis, wenn Text schlecht lesbar wird
- Demo-Seiten mit einem Klick: Startseite, Shop bzw. Termine, Über uns, Kontakt und Platzhalter für Rechtstexte
- Startseite mit Bild-Slider, Produkt- und Terminseiten mit Bildergalerie
- Warenkorb als Seitenleiste (Shop) und mobile Navigation
- Alle Schriften liegen auf deinem Server, nichts wird von fremden Diensten geladen
