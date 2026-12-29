# Changelog

Alle nennenswerten Änderungen an diesem Projekt werden hier dokumentiert.
Format angelehnt an [Keep a Changelog](https://keepachangelog.com/de/1.0.0/),
Versionierung nach [SemVer](https://semver.org/lang/de/).

## [3.0.5] - 2026-12-29

### Geändert
- **Feste Aktualisierungszeiten:** 07:00, 13:00 und 19:00 Uhr (deutscher Zeit), ausgelöst durch cron-job.org (seit 26.10. eingerichtet, seitdem stabil). GitHubs eigener Cron wurde entfernt, weil er unregelmäßige Zusatzläufe erzeugte. Footer und Beschreibung nennen die Zeiten wieder.
- Workflow auf `actions/checkout@v7` und `actions/setup-python@v7` gehoben (Node-20-Warnung).
- Projekt-Doku unter `docs/helixnotes/`.

### Behoben
- **Zwei abgewiesene Pushes** (16.11., 21.12.): Der Workflow checkt jetzt den aktuellen Stand von `main` aus und führt vor dem Push ein Rebase aus.
- **CZ-Seite ohne Daten** (24.–26.10.): mbenzin.cz hatte ein Quellen-Label in das Preisfeld eingefügt; der Parser liest jetzt nur die Zahl, und eine Region ohne Stationen überschreibt die letzten Daten nicht mehr.

## [3.0.4] - 2026-10-09

### Behoben
- **Wechselkurs-Abruf konnte den ganzen Lauf abbrechen.** Ein Lese-Timeout bei frankfurter ließ zum zweiten Mal (24.09., 07.10.) die komplette Aktualisierung scheitern, obwohl sich der Kurs kaum bewegt. Der Abruf versucht es jetzt dreimal und nutzt notfalls den zuletzt gespeicherten Kurs. Außerdem wird direkt `api.frankfurter.dev` aufgerufen (die alte `.app`-Adresse leitet nur noch weiter und ist als veraltet markiert); die Quellenangabe lautet entsprechend "frankfurter.dev".

### Geändert
- **Zeitplan der automatischen Aktualisierung.** GitHubs Scheduler arbeitet seit dem 30.09. unzuverlässig (Läufe kommen Stunden zu spät, der Morgenlauf fiel seit dem 01.10. praktisch aus, dafür kam täglich ein Lauf gegen 23:30 Uhr). Die Startzeiten liegen jetzt nicht mehr auf voller Stunde (GitHub rät wegen Lastspitzen davon ab), dazu gibt es einen zusätzlichen Auffang-Lauf am Vormittag. Der Footer nennt deshalb keine festen Uhrzeiten mehr, sondern "mehrmals täglich (morgens, mittags und abends) – die genauen Zeiten schwanken je nach Auslastung".
- **mbenzin.cz-Diagnose:** In 2 der letzten 12 Läufe antwortete mbenzin.cz trotz gültigem Schlüssel mit `403` (alle Regionen, nur vorübergehend; die App zeigte dann die letzten Preise weiter). Bei einem Fehlschlag protokolliert das Skript jetzt Statuscode, Server-Header und den Anfang der Antwort, damit die Ursache beim nächsten Mal erkennbar ist.

## [3.0.3] - 2026-10-04

### Behoben
- **Tankrechner: "Kosten einfache Strecke" und "Endersparnis" blieben bei leerem Km-Feld sichtbar** und zeigten dabei alte, nicht mehr passende Werte (z. B. +7,15 € Endersparnis, während die Ampel korrekt ohne Weg rechnete). Ursache: Seit v2.12.5 haben die Ergebnis-Kacheln `display:flex`, was das `hidden`-Attribut überstimmt (nur im Claude-Artifact verhinderte dessen eigenes CSS das; auf der Webseite nicht). Eine globale `[hidden]{display:none}`-Regel stellt das Ausblenden wieder her – betrifft auch die Ampel-Box, die bei 0 Litern nicht verschwand.

## [3.0.2] - 2026-10-04

### Geändert
- **Ampel: Hinweiszeile in Klammern.** "(Berechnet mit den angezeigten Preisen; bis zur Ankunft können sie sich ändern.)" steht jetzt in Klammern und wirkt dadurch als Nebenbemerkung. Die Warnung bei veralteten CZ-Preisen bleibt bewusst ohne Klammern.

## [3.0.1] - 2026-10-04

### Geändert
- **Ampel: Gelb bei einer Ersparnis unter 10 €.** Einstellige Beträge sind den Weg meist nicht wert. Die Stufen sind jetzt: Rot = keine Ersparnis, Gelb ("Wenig lukrativ") = Endersparnis unter 10 €, Grün = ab 10 €. Vorher galt gelb nur bei weniger als 3 % des Tankpreises (mindestens 2 €).

## [3.0.0] - 2026-10-04

Meilenstein-Version: die App ist mit den letzten Ausbaustufen vom reinen Preisvergleich zu einer Entscheidungshilfe geworden. Keine inkompatiblen Änderungen für Nutzer; der Versionssprung markiert den Funktionsumfang. Die Neuerungen seit v2.11 im Überblick (Details in den Einträgen darunter):

### Neu
- **Ampel "Lohnt sich das Tanken?"** im Tankrechner – berücksichtigt Entfernung und Verbrauch, zeigt die Rechnung, den Break-even (maximale Entfernung / Mindest-Liter) und einen Rückblick auf die letzten 14 Tage (v2.13).
- **Standort-Button (GPS)** zur automatischen Regionswahl, zusätzlich zur PLZ-Eingabe (v2.12.0).
- **Grenzübergang Ebmath/Bad Elster ↔ Hazlov** in der Region Vogtland (v2.12.0).
- **Einheitliche Region-Namen** "Grenzgebiet Sachsen-Vogtland" usw. (v2.12.0).
- **Ehrliche Datenstand-Anzeige:** "veraltet · X Tage" in der Tschechien-Spalte, wenn die CZ-Preise nicht aktuell sind (v2.12.2).

### Verbessert
- **Zuverlässigerer Preisabruf:** Zugangsschlüssel von mbenzin.cz, Fallback auf die letzten Daten pro Region statt Totalausfall (v2.12.1, v2.12.3).
- **Sichtbare Quellenangabe** mit Links auf mbenzin.cz und Tankerkönig im Footer (v2.12.3–v2.12.7).
- **Verständlicherer Preisvergleich** in einer Zeile mit Fußnote (v2.12.6–v2.12.8) und lesbare Stations-Dropdowns im Tankrechner (v2.12.5).
- Google-Maps-Links nutzen echte Koordinaten (v2.11.7).

## [2.13.1] - 2026-10-04

### Geändert
- **Ampel zeigt die Fahrtkosten ausdrücklich.** Die "Kosten einfache Strecke" flossen schon in das Urteil ein, waren dort aber nicht zu sehen. Die Ampel enthält jetzt eine Rechenzeile ("10,44 € Ersparnis − 8,09 € Kosten einfache Strecke (60 km) = 2,34 €"). Ist noch keine Entfernung eingetragen, weist sie darauf hin, dass ohne Weg gerechnet wurde und wo man die Kilometer einträgt.

## [2.13.0] - 2026-10-04

### Hinzugefügt
- **Ampel "Lohnt sich das Tanken?" im Tankrechner.** Unter den Ergebnis-Kacheln zeigt eine Ampel (grün / gelb / rot, mit Text, nicht nur Farbe), ob sich die Fahrt zur CZ-Station bei den aktuellen Preisen lohnt – unter Berücksichtigung von Entfernung und Verbrauch. Gelb ("Knapp") heißt: Endersparnis unter 3 % des deutschen Tankpreises (mindestens 2 €), also klein genug, dass eine gewöhnliche Preisänderung bis zur Ankunft sie aufzehren könnte. Dazu: Break-even ("Bei 40 Litern lohnt sich ein Weg bis ca. 77 km" und – bei eingetragenem Umweg – "mindestens ca. 32 Liter") sowie ein Rückblick, an wie vielen der letzten 14 Tage dieselbe Auswahl bei dem damaligen Preisabstand rentabel gewesen wäre. Bewusst keine Prozent-Wahrscheinlichkeit: bei nur 14 Tagen gemittelter Historie wäre das Scheingenauigkeit. Sind die CZ-Preise veraltet (Badge), weist die Ampel ausdrücklich darauf hin.

## [2.12.8] - 2026-10-04

### Geändert
- **Preisvergleich mit Fußnote.** Der Preisunterschied in der grünen Zeile trägt jetzt einen Stern, darunter steht eine kurze Erklärung: "* Preisunterschied zwischen der günstigsten Tankstelle im CZ-Bereich und der günstigsten in Deutschland".

## [2.12.7] - 2026-10-04

### Geändert
- **Schlanker.** Die "Quelle: …"-Zeilen unter den beiden Stationslisten und die ausführliche Erklärzeile unter dem Preisvergleich (v2.12.4/v2.12.6) entfallen wieder; die grüne Zeile ("Tanken in Tschechien ist günstiger: … pro Liter") genügt. Die Quellenangabe mit Links auf mbenzin.cz und Tankerkönig bleibt im hervorgehobenen Footer-Block "Datenquellen".

## [2.12.6] - 2026-10-04

### Geändert
- **Preisvergleich unter den Stationslisten verständlich erklärt.** Die Kurzanzeige "CZ günstiger · 0,221 €/l · 11.1%" war für Außenstehende nicht nachvollziehbar. Jetzt steht dort ein ganzer Satz ("Tanken in Tschechien ist günstiger: 0,261 € pro Liter (12,7 % weniger)") und darunter eine Erklärung, was verglichen wird: die jeweils günstigste Station in Tschechien und Deutschland (mit Name, Ort und Preis), für die gewählte Kraftstoffart, Kronen zum aktuellen Kurs umgerechnet, bezogen auf einen Liter – mit Verweis auf den Tankrechner für die tatsächliche Ersparnis. Prozentwert jetzt mit Dezimalkomma und stets relativ zur teureren Seite berechnet (auch wenn Deutschland einmal günstiger sein sollte).

## [2.12.5] - 2026-10-04

### Geändert
- **Tankrechner: Stations-Dropdowns zeigen den vollen Text.** Die Auswahlfelder für CZ- und DE-Station waren auf 220 px begrenzt und schnitten Einträge wie "Tank ONO · Cheb, Horní Vojtanov 39 — 43.50 Kč" ab; sie passen sich jetzt der Breite des längsten Eintrags an (auf dem Handy volle Breite, ohne die Seite zu verbreitern).
- **Ergebnis-Kacheln auf einer Höhe.** Bei zugeschalteten Umwegkosten brach die Beschriftung "Kosten einfache Strecke" auf zwei Zeilen um und schob ihren Wert tiefer als die anderen; die Werte aller Kacheln stehen jetzt unabhängig vom Zeilenumbruch auf einer Linie.

## [2.12.4] - 2026-10-04

### Geändert
- **Quellenangaben deutlich sichtbarer.** mbenzin.cz konnte die Nennung als Quelle auf der Seite nicht finden (bisher nur dezenter, grauer Footer-Text). Jetzt steht unter jeder Stationsliste ein eigener Hinweis "Quelle: mbenzin.cz" bzw. "Quelle: Tankerkönig (CC BY 4.0)" mit unterstrichenem Link, und der Footer hat einen abgesetzten, hervorgehobenen Block "Datenquellen" mit Links auf mbenzin.cz und Tankerkönig (dessen CC-BY-Lizenz ebenfalls eine Nennung verlangt).

## [2.12.3] - 2026-10-04

### Behoben
- **CZ-Preise werden wieder live aktualisiert.** mbenzin.cz hat auf Anfrage einen Zugangsschlüssel für den automatisierten Abruf ausgestellt (Limit 60 Seiten/Stunde, unser Bedarf liegt bei ca. 7 Seiten × 3 pro Tag). Der Schlüssel liegt als GitHub-Actions-Secret `MBENZIN_API_KEY` (nicht im Repo) und wird als Header `X-Mbenzin-Klic` mitgesendet; der Abruf nutzt dazu einen browserähnlichen, aber identifizierbaren User-Agent (ein nacktes `Mozilla/5.0` wird von der Seite weiterhin auf TCP-Ebene abgewiesen). Erkennt das Skript statt echter Daten die "Ověřuji prohlížeč…"-Zwischenseite (Schlüssel fehlt/ungültig), wird der Abruf als Fehler behandelt, statt eine Region mit einer leeren Stationsliste zu überschreiben.

### Geändert
- **Quellenangabe mit Link.** Als Bedingung für den Zugang zeigt der Footer die CZ-Datenquelle jetzt als sichtbaren Link auf mbenzin.cz (bisher nur Text).

## [2.12.2] - 2026-10-02

### Behoben
- **CZ-Preise wurden seit über zwei Wochen lautlos nicht mehr aktualisiert.** mbenzin.cz hat eine JavaScript-"Browser-Verifizierung" eingeführt, die automatisierte Anfragen (ohne echten Browser) abweist – der in v2.12.1 eingebaute Fallback hat den Skriptlauf dadurch zwar korrekt vor dem Absturz bewahrt, aber auch verschleiert, dass die tschechischen Preise seit dem 18.09. eingefroren waren, ohne jeden Hinweis in der App. Jede Region trägt jetzt einen eigenen `cz.updatedAt`-Zeitstempel, unabhängig vom DE-/Gesamtstand; ist dieser älter als 36 Stunden, zeigt die Tschechien-Spalte jetzt ehrlich "veraltet · X Tage" an (mit Tooltip für den genauen Zeitpunkt), statt die alten Preise unkommentiert als aktuell darzustellen.
- Kontakt zu mbenzin.cz aufgenommen, da deren Verifizierungsseite ausdrücklich einen Zugangsschlüssel für Skripte anbietet – sobald verfügbar, wird der Abruf entsprechend umgestellt.

## [2.12.1] - 2026-09-17

### Behoben
- **Automatische Preisaktualisierung brach mit einem GitHub-Actions-Fehler ab.** mbenzin.cz hat einzelne Anfragen von GitHub-Actions-Runnern mit `403 Forbidden` beantwortet (offenbar IP-bezogen und nicht dauerhaft – ein manuell angestoßener Lauf kurz darauf lief wieder normal). Da bislang jeder CZ-Abruf einer Region den gesamten Skriptlauf abbrach, blieb dadurch die komplette Aktualisierung stehen – auch die von mbenzin.cz unabhängige DE-Seite (Tankerkönig) und alle anderen Regionen. `scripts/update_prices.py` versucht jetzt pro Tankstellen-Ort einen kurzen Retry und fällt bei anhaltendem Fehler nur für die betroffene Region auf die zuletzt bekannten CZ-Daten zurück (kein Absturz mehr) – die anderen Regionen sowie die DE-Seite aktualisieren sich unabhängig davon weiter. Der Preisverlauf-Eintrag für den Tag wird in diesem Fall nicht mit veralteten CZ-Daten überschrieben, sondern bleibt wie er war, bis ein späterer Lauf am selben Tag wieder frische Daten liefert.

## [2.12.0] - 2026-09-12

### Hinzugefügt
- **Standort-Button (GPS).** Neben der PLZ-Eingabe gibt es jetzt "📍 Standort verwenden" – fragt per Browser-Geolocation den aktuellen Standort ab und wählt automatisch die nächstgelegene Region, genau wie die PLZ-Eingabe (inkl. der ehrlichen "im Umkreis"/"nicht wirklich in der Nähe"-Logik für die nächste DE-Station). Funktioniert auf allen Geräten, gedacht vor allem für unterwegs auf dem Handy. Bei verweigerter Berechtigung, Timeout oder fehlender Geolocation-Unterstützung erscheint eine klare Fehlermeldung statt eines hängenden Buttons.
- **Grenzübergang Ebmath/Bad Elster ↔ Hazlov/Hranice bei Aš (Region Vogtland).** Diese Tankstelle (Suchopár, Hazlov 445) fehlte bisher komplett, da Hazlov keine eigene mbenzin.cz-Seite hat – wird jetzt wie schon bei anderen Orten in dieser Situation über die Seite eines Nachbarorts (hier: Aš) mitgeholt und passend gefiltert.

### Geändert
- **Region-Namen vereinheitlicht.** Aus "Sachsen · Vogtland" usw. wird jetzt konsequent "Grenzgebiet Sachsen-Vogtland" (entsprechend für alle 5 Regionen) – macht auf einen Blick klar, dass es um den jeweiligen Grenzabschnitt geht, nicht nur um ein Bundesland/eine Region für sich.

## [2.11.7] - 2026-09-10

### Behoben
- **Google-Maps-Link zeigte teils auf die falsche Tankstelle.** Der Link wurde bisher per Namens-/Ortssuche gebildet, wobei Google gelegentlich eine andere, ähnlich benannte Station in der Nähe fand statt der gemeinten. DE-Stationen haben über Tankerkönig echte Koordinaten – der Link nutzt jetzt diese exakten Koordinaten statt einer Textsuche, betrifft alle DE-Pins (Hauptliste, PLZ-Ergebnis). CZ-Stationen haben keine Koordinaten (mbenzin.cz liefert keine) und bleiben bei der Namens-/Ortssuche.

## [2.11.6] - 2026-09-09

### Geändert
- **"Über diese App"-Link verschoben.** Störte im Header die Optik neben Titel und Versionsnummer – jetzt rechtsbündig neben der Überschrift "Stationen im Grenzgebiet". Header wieder wie vor v2.11.5.

## [2.11.5] - 2026-09-09

### Hinzugefügt
- **Einfache App-Beschreibung.** Neue Datei `BESCHREIBUNG.md` erklärt kurz und nicht-technisch, was die App macht, wie man sie benutzt und woher die Daten kommen. Direkt aus der App heraus erreichbar über den neuen Link "ⓘ Über diese App" im Header, neben der Versionsnummer.

## [2.11.4] - 2026-09-09

### Geändert
- **Header-Layout überarbeitet.** Titel und Untertitel stehen jetzt linksbündig direkt untereinander ("T" von "Tankpreise" genau über dem "T" von "Tankstellen"), das Logo davor ist größer und erstreckt sich über beide Zeilen statt nur neben dem Titel zu stehen.

## [2.11.3] - 2026-09-09

### Geändert
- **Umweg-Feld auf einfache Strecke umgestellt.** "Zusätzliche km (Hin+Zurück)" hieß bisher, dass man die volle Hin- und Rückfahrt eintragen musste. Jetzt zählt die einfache Strecke zur CZ-Station – realistischer, da man auf dem Hinweg meist noch in Deutschland getankt hat. Feld und Kachel entsprechend umbenannt ("Zusätzliche km (einfache Strecke)", "Kosten einfache Strecke").

## [2.11.2] - 2026-09-09

### Behoben
- **Heimat-Tankstelle blieb beim Regionswechsel nicht bestehen.** Nach PLZ-Bestätigung wechselte die im PLZ-Umkreis gefundene Tankstelle (Info-Box wie Tankrechner) beim Wechsel auf eine andere Region auf einen unpassenden Ersatzwert der neu gewählten Region (z. B. eine 100+ km entfernte Station). Die Heimat-Tankstelle wird jetzt immer gegen die Region ermittelt, die bei der PLZ-Bestätigung tatsächlich gefunden wurde – bleibt beim Durchklicken anderer Regionen zum Vergleich bestehen und ändert sich nur bei einer neuen PLZ-Eingabe. Kraftstoffwechsel aktualisiert weiterhin korrekt den Preis der Heimat-Tankstelle.

## [2.11.1] - 2026-09-09

### Behoben
- **Kosten Hin- und Rückfahrt rechnete zum falschen Preis.** Die Fahrtkosten des Umwegs wurden zum DE-Preis bewertet – logisch falsch, da man ja gerade deshalb nach CZ fährt, um dort günstiger zu tanken. Rechnet jetzt zum CZ-Preis (in Euro umgerechnet), macht die Endersparnis realistischer.

## [2.11.0] - 2026-09-09

Feedback aus einem Kunden-Test.

### Geändert
- **Tankrechner: DE-Station folgt jetzt der PLZ-Auswahl.** Nach Eingabe der PLZ war die im Umkreis gefundene günstigste DE-Tankstelle bisher nur in der grünen Info-Box zu sehen, im Tankrechner selbst stand aber weiterhin die günstigste Station der ganzen Region. Sie steht jetzt immer als erster Eintrag im DE-Station-Dropdown und ist automatisch vorausgewählt – bleibt auch beim Wechsel von Region oder Kraftstoffart konsequent an die PLZ gekoppelt (wird für die jeweils neue Auswahl passend neu ermittelt), statt stillschweigend auf die regionsweit günstigste Station zurückzufallen.
- **Fahrtkosten-Aufschlüsselung im Tankrechner übersichtlicher.** Statt nur einer "Netto-Ersparnis" zeigt der Rechner jetzt die volle Rechenkette als fünf Kacheln: Preis CZ-Station, Preis DE-Station, Ersparnis in CZ, Kosten Hin- und Rückfahrt, Endersparnis. Erscheint weiterhin nur, wenn eine Distanz eingetragen wurde.

## [2.10.3] - 2026-09-09

### Hinzugefügt
- **Logo/Favicon.** Eine eigene Bildmarke: ein Tropfen, links in Vogtland-/CZ-Blau, rechts in DE-Rostorange geteilt – Tankstellen-Symbolik plus die Grenzvergleichs-Idee in einem Zeichen. Erscheint als kleines Icon vor dem Titel im Header (nutzt dieselben CSS-Variablen wie der Rest der App, passt sich also automatisch Hell-/Dunkelmodus an) und als eigenständige `favicon.svg` im Browser-Tab (mit eigenem `prefers-color-scheme`-Umschalter, da Favicons keinen Zugriff auf die Seiten-eigenen CSS-Variablen haben).

## [2.10.2] - 2026-09-09

### Geändert
- **Preisverlauf-Chart: horizontales Scrollen statt Zusammenquetschen.** Nutzer bemängelte, dass die Datumsbeschriftung unzentriert/unprofessionell aussah, weil alle Balken in eine feste Breite gepresst wurden. Jeder Tag bekommt jetzt eine feste Breite; wird der Bereich breiter als die Spalte, erscheint eine dezente Scroll-Leiste (statt alles zu stauchen). Beim Laden wird automatisch bis zum aktuellen Tag nach rechts gescrollt, ältere Tage sind einen Wisch/Scroll entfernt. Datumsbeschriftung zeigt dadurch jetzt immer jedes einzelne Datum, zentriert unter dem jeweiligen Balken – kein Anfang/Mitte/Ende-Kompromiss mehr nötig. Pfeiltasten-Navigation scrollt die fokussierte Position bei Bedarf automatisch ins Bild.

## [2.10.1] - 2026-09-09

### Entfernt
- Zeile "X von 30 Tagen gefüllt. Der Verlauf wächst täglich weiter." unter dem Preisverlauf entfernt – keine Information, die Endnutzer:innen brauchen.

### Geändert
- Preisverlauf-Fenster von 30 auf **14 Tage** verkürzt – reicht als Rückblick.
- Jede Mini-Chart-Spalte hat jetzt eine sichtbar hervorgehobene Nulllinie (Basis, von der alle Balken ausgehen), statt nur der beiden dünnen Hilfslinien.
- Datumsbeschriftung unter den Balken zeigt bis 8 Tage jedes Datum einzeln statt nur Anfang/Mitte/Ende – bei wenigen Tagen wirkten die übersprungenen Daten wie fehlende Daten. Ab 9 Tagen (und im vollen 14-Tage-Fenster) bleibt die knappere Anfang/Mitte/Ende-Beschriftung, damit es nicht zu eng wird.

## [2.10.0] - 2026-09-09

### Hinzugefügt
- **Tankrechner: Fahrtkosten des Umwegs gegenrechnen.** Zwei neue, optionale Felder ("Zusätzliche km (Hin+Zurück)", "Verbrauch (l/100km)") berechnen die Spritkosten der Extra-Fahrt zur CZ-Station (zum DE-Preis) und zeigen eine "Netto-Ersparnis" zusätzlich zur bisherigen Brutto-"Ersparnis in CZ". Bei 0 km (Standard) bleibt alles wie bisher – die neue Kachel erscheint erst, wenn eine Distanz eingetragen wird. Der Verbrauch-Standardwert richtet sich nach der oben gewählten Kraftstoffart (Diesel 5,5 l/100km, Benzin 7,5 l/100km) und bleibt beim Wechsel der Kraftstoffart automatisch synchron, außer man hat ihn schon selbst geändert.
- **Preisverlauf: 30-Tage-Spanne.** Unter dem aktuellen Durchschnittspreis zeigt jede Mini-Chart-Spalte jetzt zusätzlich "Spanne X € – Y €" (Minimum/Maximum der sichtbaren Tage) – Einordnung, ob der aktuelle Preis eher am oberen oder unteren Ende der letzten Wochen liegt.

## [2.9.6] - 2026-09-09

### Hinzugefügt
- Google-Maps-Link an der im PLZ-Feld ermittelten nächstgelegenen Tankstelle (Umkreis-Ergebnis in Deutschland) – vorher gab es den Link nur in der Haupttabelle.

### Geändert
- Wechselkurs-Zeile über der Stationsliste zeigt jetzt "1 € = 24,19 Kč *" statt zusätzlich die Quelle auszuschreiben; die Fußnote (*) verweist auf die bereits vorhandene, ausführlichere Quellenangabe im Footer.
- Standard-Literzahl im Tankrechner von 50 auf 40 geändert.

## [2.9.5] - 2026-09-08

### Hinzugefügt
- Kurzer Hinweistext unter der Preisverlauf-Überschrift: "Bezieht sich immer auf die oben ausgewählte Region – beim Wechseln der Region ändert sich auch der Verlauf." Macht die Kopplung an die Region-Auswahl explizit, statt sie implizit vorauszusetzen.

## [2.9.4] - 2026-09-08

### Geändert
- Preisverlauf-Referenzpreis: statt der günstigsten Station pro Tag wird jetzt der **Durchschnittspreis über alle gefundenen Stationen** je Seite und Kraftstoff verwendet (`update_prices.py`: `cheapest()`/`estimate_*()` durch `average_price()`/`average_e5()`/`average_premium()` ersetzt). Grund: die günstigste CZ-Station blieb tagelang exakt gleich (dieselbe Station, unveränderter Preis) – der Chart zeigte dadurch keine erkennbare Bewegung, obwohl sich der Markt insgesamt sehr wohl bewegt. Der Durchschnitt über alle Stationen zeigt einen echten, repräsentativen Trend. Betrifft nur die Verlaufs-/Chart-Berechnung – die Hauptliste zeigt weiterhin jede einzelne Station mit der echten, markierten günstigsten.
- Überschrift entsprechend angepasst: "Preisverlauf (letzte 30 Tage, Durchschnittspreis aller Stationen pro Tag)".

## [2.9.3] - 2026-09-08

### Entfernt
- Erklärsatz unter der Preisverlauf-Überschrift ("Jede Seite mit eigener Skala …") gestrichen – keine Information, die Endnutzer:innen brauchen.
- Die "± X,XXX € ggü. Vortag"-Zeile unter dem Tagespreis je Chart entfernt: mit noch wenig Historie zeigte sie fast immer "+0,000 €" (der günstigste Anbieter ändert seinen Preis selten von einem Tag auf den nächsten), was eher nach kaputter Anzeige aussah als nützliche Information zu liefern.

### Geprüft
- Bestätigt, dass der Preisverlauf für jede Region bereits die günstigste Tankstelle des jeweiligen Tages als Referenzpreis nutzt (`cheapest()` in `scripts/update_prices.py`, seit v2.1.0) – gilt identisch für alle fünf Regionen inkl. der neuen Dresden/Osterzgebirge und Oberlausitz, keine Codeänderung nötig.

## [2.9.2] - 2026-09-08

### Geändert
- Reihenfolge im Region-Dropdown: **Bayern · Oberfranken** steht jetzt an letzter Stelle (Übersichtlichkeit) – die vier sächsischen Regionen bleiben zusammen an der Spitze.

## [2.9.1] - 2026-09-08

### Geändert
- Region- und Kraftstoff-Auswahl sind jetzt native Dropdown-Menüs (`<select>`) statt Button-Reihen – bei fünf Regionen wirkten die Buttons unübersichtlich. Beide Auswahlfelder nutzen dieselbe Optik für ein einheitliches Bild.

## [2.9.0] - 2026-09-08

### Hinzugefügt
- Zwei neue Regionen: **Sachsen · Dresden/Osterzgebirge** (Bad Gottleuba-Berggießhübel/Pirna ↔ Krásný Les, der A17/D8-Autobahn-Grenzübergang Dresden–Prag) und **Sachsen · Oberlausitz** (Zittau/Bautzen ↔ Hrádek nad Nisou). Vor der Recherche kurz per Websuche verifiziert, welche Übergänge in dieser Gegend tatsächlich relevant sind (A17/D8 als Hauptverbindung, Zittau/Hrádek nad Nisou für die Oberlausitz) statt zu raten.
  - CZ-Seite Dresden: weder "Krásný Les" noch "Petrovice" (die Orte direkt am Autobahn-Grenzübergang) haben eine eigene mbenzin.cz-Seite – "Chabarovice" ist eine gültige, nach Entfernung sortierte Nachbarseite, die Chlumec, Ústí nad Labem und Krupka (Erzgebirgs-Grenzort) bereits ohne Filterung sinnvoll abdeckt.
  - CZ-Seite Oberlausitz: Hrádek nad Nisou liegt direkt gegenüber Zittau, mit eigener mbenzin.cz-Seite und echten Stationen 0–200 m von der Grenze entfernt.
  - Bautzen (~41 km von Zittau, genauso außerhalb des 25-km-Suchradius wie Werdau in Vogtland) bekommt nach demselben Muster einen eigenen `plz_extra_anchors`-Suchanker – Stationen fließen nur in die PLZ-Umkreissuche ein, nicht in die Grenzvergleichstabelle.

### Geändert
- Regions- und Kraftstoff-Auswahl stehen jetzt untereinander (statt nebeneinander) und haben jeweils eine eigene Beschriftung ("Region" / "Kraftstoff") – bei jetzt fünf Regionen wäre eine Zeile zu voll geworden.

## [2.8.1] - 2026-09-08

### Geändert
- Kosmetik: Footer-Untertitel im Banner von "Echte Stationen im deutsch-tschechischen Grenzgebiet" zu "Tankstellen im deutsch-tschechischen Grenzgebiet" gekürzt.
- PLZ-Ergebnisfeld: Label-Reihenfolge von "Günstigste Tankstelle in DE im Umkreis deiner PLZ" zu "Günstigste Tankstelle im Umkreis deiner PLZ in Deutschland" geändert (Land ausgeschrieben statt "DE"-Kürzel). Gleiche Umformulierung auch beim Fallback-Label ("... in dieser Region in Deutschland").

## [2.8.0] - 2026-09-08

### Geändert
- Nutzer merkte an: "die günstigste Tankstelle in Werdau und Umgebung ist doch nicht Auerbach?" – berechtigter Einwand, denn der v2.7.1-Fallback zeigte bei Werdau die nächstgelegene Station in unserem Datensatz (25,2 km entfernt), aber immer noch unter dem Label "im Umkreis deiner PLZ" – irreführend bei so einer Distanz. Jetzt gibt es drei klar unterschiedene Zustände: echte Station im Umkreis (grün, mit Distanz), keine Station im Umkreis mit ehrlichem Hinweis "nicht wirklich in der Nähe" (neutral eingefärbt), oder – ohne Koordinaten – "günstigste in der Region" ohne Distanzangabe.
- Umkreis-Radius von 12 auf 5 km verkleinert (Nutzerwunsch) – zeigt jetzt nur noch Stationen, die wirklich in Fußweite/kurzer Fahrt liegen, nicht mehr "irgendwo in der Region".
- Für 08412 Werdau (~42 km vom Vogtland-Suchzentrum Klingenthal entfernt, also außerhalb des normalen 25-km-Suchradius) gibt's jetzt einen eigenen, kleineren Tankerkönig-Suchanker (10 km um Werdau) – bestätigt durch einen Abgleich mit [ich-tanke.de](https://ich-tanke.de/tankstellen/super-e5/umkreis/werdau/), das reale nahegelegene Stationen (JET Werdau, ARAL Werdau, STAR Fraureuth u. a.) zeigte, die in unserem bisherigen Datensatz schlicht fehlten. Diese zusätzlichen Stationen fließen nur in die PLZ-Umkreissuche ein, nicht in die CZ/DE-Grenzvergleichstabelle (dafür bleiben nur die grenznahen Stationen relevant). `scripts/update_prices.py` unterstützt jetzt beliebige zusätzliche `plz_extra_anchors` pro Region für künftige ähnliche Fälle.
- Preisverlauf-Balkendiagramm "filigraner" gemacht (Nutzerwunsch): dünnere Balken mit mehr Zwischenraum, plus eine helle Positionsmarkierung an der Balkenspitze – die das Auge exakter vergleichen kann als die Länge zweier fast gleich hoher Balken. Damit bleiben Tagesunterschiede trotz ehrlicher Nulllinie (siehe v2.7.0) besser erkennbar.

## [2.7.1] - 2026-09-08

### Behoben
- Nutzer meldete falsches Ergebnis: Bei PLZ 08412 (Werdau) zeigte das PLZ-Ergebnisfeld eine Tankstelle in Schönheide als "≈ 7,0 km von deiner PLZ" an – tatsächlich liegen beide Orte weit auseinander. Ursache: der Referenzpunkt für die Umkreissuche (v2.7.0) war die DE-Station, deren *eigene* Postleitzahl der eingegebenen PLZ numerisch am nächsten lag – das ist keine verlässliche Näherung, da deutsche Postleitzahlen nicht nach geografischer Nähe sortiert sind. Werdaus PLZ (08412) hatte zufällig eine Station mit ähnlicher PLZ-Zahl, die real aber weit entfernt liegt.
- Fix: eigene Tabelle mit echten Koordinaten (Wikipedia-Werte) für jeden Ort, der einer PLZ in der App zugeordnet ist – die Umkreissuche nutzt jetzt die tatsächliche Position der eingegebenen PLZ als Referenzpunkt, nicht mehr den Umweg über eine zufällig ähnliche Stations-PLZ. Betrifft alle PLZ, nicht nur Werdau. Für PLZ ohne hinterlegte Koordinaten bleibt der Rückfall auf "günstigste in der Region" bestehen (kein falscher Distanzwert wird mehr angezeigt).

## [2.7.0] - 2026-09-08

### Geändert
- "Günstigste Tankstelle in DE" im PLZ-Ergebnisfeld meint jetzt wirklich die günstigste Station **im Umkreis der eingegebenen PLZ**, nicht mehr einfach die günstigste in der ganzen Region. Umsetzung ohne externe Geocoding-Abfrage: Tankerkönig liefert ohnehin echte Koordinaten (`lat`/`lng`) und die Postleitzahl jeder DE-Station – `scripts/update_prices.py` speichert diese jetzt mit in `data.json`. Die App sucht die eigene DE-Station, deren echte PLZ der eingegebenen am nächsten liegt, nutzt deren reale Koordinaten als Referenzpunkt und wählt per Haversine-Distanz die günstigste Station im 12-km-Umkreis (sonst die nächstgelegene). Zeigt zusätzlich die Entfernung an. Ohne passende Referenzstation (z. B. Fallback-Daten ohne Koordinaten) bleibt das bisherige Verhalten ("günstigste in der Region") als Rückfallebene erhalten.
- Preisverlauf-Chart von Linien- auf Balkendiagramm umgestellt: ein Balken pro Tag, letzte 30 Tage. Balken wachsen jetzt von einer echten Nulllinie (Balkenlänge codiert Betrag – anders als bei einer Linie darf die Achse hier nicht gekappt werden), mit Hover-/Fokus-Tooltip pro Balken statt Fadenkreuz. Kleine Multiples (eigene Skala für CZ/DE) und die Kopfzeile mit aktuellem Wert/Vortags-Delta bleiben wie in v2.3.0.

## [2.6.1] - 2026-09-07

### Behoben
- Nutzerfrage beantwortet: "Tank ONO" in Cheb/Horní Vojtanov (nahe Skalná/Vojtanov) fehlte in der Sachsen · Erzgebirgskreis/Bayern-Oberfranken-Stationsliste. Ursache: mbenzin.cz listet zwei physisch unterschiedliche Tank-ONO-Filialen unter identischem `addressLocality="Cheb"` – unsere Duplikatserkennung verglich bisher nur `(Name, Ort)` und verwarf die zweite Station fälschlich als Duplikat. Fix: Duplikatserkennung nutzt jetzt die eindeutige Detailseiten-URL jeder Station statt `(Name, Ort)`. Zusätzlich wird die `streetAddress` (falls von mbenzin.cz separat angegeben) an den Ortsnamen angehängt, damit gleichnamige Stationen im selben Ort in der App unterscheidbar sind (z. B. "Cheb, Horní Vojtanov 39").
- Da mbenzin.cz seine "nächstgelegene"-Sortierung relativ zum Ortszentrum (hier: Cheb) berechnet, nicht relativ zum tatsächlichen Grenzübergang, landete die Horní-Vojtanov-Filiale weit hinten in der Rohliste und wäre trotz Dedupe-Fix von der Top-10-Begrenzung abgeschnitten worden. Neue, optionale Prioritäts-Stichwörter (`cz_priority_keywords`) heben bekannte grenznahe Treffer vor dem Kürzen nach oben – für Bayern · Oberfranken aktuell "Vojtanov" und "Skalná".

## [2.6.0] - 2026-09-07

### Hinzugefügt
- Nach Bestätigung der PLZ erscheint direkt unter dem PLZ-Feld ein separates Ergebnisfeld mit der aktuell günstigsten DE-Tankstelle für die gewählte Region und den gewählten Kraftstoff (Name, Ort, Preis) – ohne dass man zur vollständigen Stationsliste weiterscrollen muss. Bleibt beim Wechsel des Kraftstoffs automatisch aktuell.

## [2.5.3] - 2026-09-07

### Hinzugefügt
- "Finden"-Button neben dem PLZ-Feld zur Bestätigung per Tap. Grund: die numerische iOS-Tastatur (`inputmode="numeric"`) zeigt keine Eingabetaste/Return an, wodurch sich die Region auf dem iPhone nicht bestätigen ließ. Enter funktioniert weiterhin (Desktop), der Button ist der zusätzliche, immer sichtbare Bestätigungsweg für Touch-Tastaturen ohne Eingabetaste.

## [2.5.2] - 2026-09-07

### Hinzugefügt
- Kurzer Beschreibungstext oberhalb des PLZ-Felds, der den Zweck erklärt ("Nicht sicher, welche der drei Regionen am nächsten liegt? ..."). Der dynamische Hinweistext darunter beschränkt sich jetzt auf die Bedienung (Eingabe + Enter, Google-Maps-Links für die Feinauswahl).

## [2.5.1] - 2026-09-07

### Geändert
- PLZ-Eingabefeld wählt die Region jetzt erst nach Bestätigung mit Enter aus, statt sofort bei der 5. eingegebenen Ziffer. Während der Eingabe zeigt der Hinweistext bereits als Vorschau an, welche Region ausgewählt würde.

## [2.5.0] - 2026-09-07

### Hinzugefügt
- Eigenes PLZ-Eingabefeld oberhalb der Regions-Auswahl: wählt automatisch die naheliegendste Region (Vogtland, Oberfranken oder Erzgebirgskreis). Basiert auf einer festen PLZ→Region-Zuordnung (bekannte Ortschaften der App-Stationsdaten als Übersteuerung, sonst grobe Zahlenbereiche je Landkreis) – keine externe Geocoding-Abfrage, da das Claude-Artifact keinen beliebigen externen Netzwerkzugriff per Fetch erlaubt (nur Skripte von der CDN-Allowlist). Bei nicht zuordenbarer PLZ bleibt die aktuelle Region unverändert und ein Hinweistext bittet um manuelle Auswahl. Für die genau nächstgelegene Station bleiben die Google-Maps-Links pro Station die Feinauswahl.

## [2.4.1] - 2026-09-07

### Geändert
- Reihenfolge der Regions-Auswahl geändert: Sachsen · Erzgebirgskreis steht jetzt vor Sachsen · Vogtland.

## [2.4.0] - 2026-09-07

### Hinzugefügt
- Dritte Region: **Sachsen · Erzgebirgskreis** (Johanngeorgenstadt ↔ Potůčky, Oberwiesenthal ↔ Boží Dar). CZ-Seite über mbenzin.cz (Jáchymov-Seite, nach Umkreis sortiert, gefiltert auf "Boží Dar"/"Potůčky" – keiner der beiden Grenzorte hat eine eigene mbenzin.cz-Ortsseite), DE-Seite über Tankerkönig-Umkreissuche um den Mittelpunkt zwischen Johanngeorgenstadt und Oberwiesenthal (25 km Radius deckt beide Grenzübergänge ab).

## [2.3.0] - 2026-09-07

### Geändert
- Preisverlauf-Chart umgebaut: statt einer Linie für CZ und DE auf einer gemeinsamen Achse jetzt zwei unabhängig skalierte Mini-Charts (Small Multiples). Grund: CZ (~1,65 €) und DE (~2,35 €) liegen preislich so weit auseinander, dass eine gemeinsame Skala die tatsächliche Tagesbewegung innerhalb jeder Linie fast unsichtbar machte. Jede Seite zeigt jetzt zusätzlich den aktuellen Wert sowie die Veränderung gegenüber dem Vortag im Kopf.
- Chart-Optik verfeinert (dünnere Linie, kleinere Endpunkt-Marker, leichtere Beschriftung).

## [2.2.3] - 2026-09-06

### Geändert
- Changelog-Link im Footer entfernt – muss nicht jeder Besucher zum GitHub-Repo geleitet werden; die Versionsnummer allein reicht als Referenz für Rückfragen.

## [2.2.2] - 2026-09-05

### Hinzugefügt
- Footer nennt jetzt das Aktualisierungs-Intervall (3× täglich, 07:00/13:00/19:00 Uhr)

## [2.2.1] - 2026-09-05

### Geändert
- Automatisierung läuft jetzt 3× täglich (07:00, 13:00, 19:00 Europe/Berlin) statt einmal – Stationsliste bleibt tagsüber frischer. Der Preisverlauf-Chart bleibt unverändert bei einem Datenpunkt pro Kalendertag (mehrfache Läufe am selben Tag überschreiben nur den heutigen Eintrag), zeigt dadurch aber den Stand nach der abendlichen Aktualisierung statt nur den frühmorgendlichen.

## [2.2.0] - 2026-09-05

### Geändert
- "Super E10"/"Super E5"-Doppelauswahl zu einer einzigen Option "Natural 95" zusammengefasst. Grund: Tschechien verkauft seit 2024 kein separates E5 mehr, daher zeigten beide Buttons auf der CZ-Seite ohnehin immer denselben Preis – das wirkte eher verwirrend als informativ. Betrifft Kraftstoff-Umschalter und Tankrechner (nutzt denselben State).
- Dazugehörige Fußnoten zu Super E5 entfernt/verschlankt.

## [2.1.2] - 2026-09-05

### Geändert
- Footer: "Tankerkönig API" zu "Tankerkönig" gekürzt
- Veralteten Hinweis "Diese Seite ruft keine Preise automatisch ab..." entfernt – gilt seit v2.1.0 nicht mehr für die GitHub-Pages-Version

## [2.1.1] - 2026-09-05

### Geändert
- Fußnote präzisiert: Tschechien hat Super E5 seit der Umstellung 2024 komplett abgeschafft (Natural 95 ist dort einheitlich E10) – der gleiche Preis bei "Super E10"/"Super E5" auf der CZ-Seite ist keine Näherung, sondern die einzige verfügbare Sorte. Vorher klang die Formulierung ("gilt 1:1 als Äquivalent") wie eine Vereinfachung.

## [2.1.0] - 2026-09-05

Echte Live-Automatisierung: keine manuellen Preis-Schnappschüsse mehr für GitHub Pages.

### Hinzugefügt
- `data.json`: Preisdaten liegen jetzt in einer eigenen JSON-Datei statt im Seiten-Code eingebettet; `index.html` lädt sie per `fetch()` und fällt bei Fehlern auf den eingebetteten Stand zurück
- `scripts/update_prices.py`: holt DE-Preise live über die Tankerkönig-API (Radius-Suche, echte Stationsdaten inkl. E10/E5/Diesel) und CZ-Preise per Scraping von mbenzin.cz (inkl. echter Premium/98-Werte, wo gemeldet), sowie den EUR/CZK-Kurs über frankfurter.app
- GitHub-Actions-Workflow (`.github/workflows/update-prices.yml`): läuft täglich 07:00 Uhr (Europe/Berlin) automatisch, aktualisiert `data.json` und committet die Änderung – läuft auf GitHub-Servern, unabhängig von jedem lokalen Rechner
- Tankerkönig-API-Key liegt als verstecktes GitHub-Actions-Secret (`TANKERKOENIG_API_KEY`), nicht im Klartext im Repo

### Geändert
- DE-Seite ist nicht mehr als "vorläufig" markiert, sobald echte Live-Daten vorliegen
- CZ-Stationsliste für Sachsen · Vogtland auf Kraslice- und Vojtanov-Orte gefiltert (die rohe mbenzin.cz-Kraslice-Seite deckt einen ganzen Landkreis bis Karlovy Vary ab)

### Bekannte Einschränkungen
- Nur die GitHub-Pages-Version (tanken.wecosys.com) wird automatisch aktualisiert. Das Claude Artifact kann aus Sandbox-Gründen nicht selbst per GitHub Action aktualisiert werden und bleibt auf manuelle Aktualisierung ("aktualisiere die Preise" im Chat) angewiesen.

## [2.0.0] - 2026-09-04

Kompletter Umbau von Länder-Durchschnitten auf echte Grenzregion-Stationen.

### Hinzugefügt
- Regions-Auswahl: **Sachsen · Vogtland** (Klingenthal/Werdau ↔ Vojtanov/Kraslice) und **Bayern · Oberfranken** (Selb ↔ Cheb/Aš)
- Echte, einzelne Tankstellen pro Region statt eines einheitlichen Länder-Durchschnitts (Quelle CZ: mbenzin.cz; Quelle DE: vorläufige manuelle Momentaufnahme, bis Tankerkönig-API-Key vorliegt)
- Alle vier Kraftstoffarten wieder verfügbar (Super E10, Super E5, Premium/98, Diesel), mit Kennzeichnung (`*`) wenn ein Wert ein Richtwert statt eines gemeldeten Preises ist
- Tankrechner: freie Auswahl der tatsächlichen CZ- und DE-Station statt automatischer Annahme der günstigsten
- Google-Maps-Link (Pin-Icon) an jeder Station, CZ und DE
- Frische-Hinweis im Status (Warnung ab > 36h altem Stand)

### Geändert
- "Benzin" konsistent in "Super E10" umbenannt
- Preisverlauf-Chart folgt jetzt Region + gewähltem Kraftstoff gemeinsam

### Bekannte Einschränkungen
- DE-Stationsdaten sind ein manueller Schnappschuss (kein Live-Feed) bis der Tankerkönig-API-Key vorliegt und eingebunden ist
- Keine automatische tägliche Aktualisierung aktiv (Cloud-Routine wegen Plattform-Limitierung deaktiviert; GitHub-Actions-Automatisierung noch nicht gebaut)

## [1.0.0] - 2026-09-03

Erste veröffentlichte Version: Länder-Durchschnittsvergleich Tschechien vs. Deutschland.

### Hinzugefügt
- Preisvergleich Benzin/Diesel, später erweitert um Super E5 und Premium (98 Oktan)
- Kronen-Euro-Umrechnung, Tankrechner, Preisverlauf-Chart
- CZ-Quelle: Tank ONO (tank-ono.cz); DE-Quelle: ADAC bundesweiter Tagesdurchschnitt
- Veröffentlichung als Claude Artifact mit `db`-Capability
- Hosting zusätzlich über eigene Domain (tanken.wecosys.com) via GitHub Pages, da IONOS-Webspace kein kostenloses SSL bot
- Copyright-Vermerk und LICENSE (All Rights Reserved)
