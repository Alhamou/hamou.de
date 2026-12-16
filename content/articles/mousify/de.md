---
title: Wie Mousify auf Zuruf Dateien öffnet, klickt und tippt
short_title: Mousify
seo_title: Mousify für Mac – Sprachsteuerung auf Englisch und Arabisch
description: Mousify ist eine Open-Source-App für den Mac. Sie liest das aktive Fenster aus, klickt und tippt auf Zuruf und versteht Befehle auf Englisch und Arabisch.
kicker: Open-Source-Tool
dek: „Open the latest screenshot on my desktop.“ Sobald das Bild erscheint, genügt „Show me the one before that.“ Mousify merkt sich, welche Datei es gerade geöffnet hat. Ein zweiter Mauszeiger zeigt dir, wohin die App klickt. Antworten erscheinen als Text.
keywords: Mousify, Sprachsteuerung Mac, arabische Sprachbefehle, syrisches Arabisch, macOS Bedienungshilfen, Swift, Gemini, OpenAI
product_line: Ein quelloffener Sprachassistent für den Mac, der das aktive Fenster ausliest und Befehle auf Englisch und Arabisch ausführt. Dafür nutzt er deinen eigenen API-Schlüssel von Google oder OpenAI.
requirements: macOS 14 oder neuer · Apple-Chip · API-Schlüssel für Gemini oder OpenAI · Zugriff auf Mikrofon und Bedienungshilfen · MIT-Lizenz
---

## Welcher Screenshot ist „der davor“?

Beim Testen einer App hast du ein Dutzend Screenshots gemacht. Jetzt suchst du den letzten vor einer Fehlermeldung. Die Dateinamen sehen fast gleich aus, aber an die Reihenfolge erinnerst du dich.

Drück einmal die rechte `⌥ Option`-Taste und bitte Mousify auf Englisch oder Arabisch, den neuesten Screenshot auf dem Schreibtisch zu öffnen. Sobald du eine Sprechpause machst, legt die App los. Drück die Taste noch einmal und sag „Open the one before that“. Mousify merkt sich für kurze Zeit, was du gefragt hast, welche Schritte es ausgeführt und welche Datei es zuletzt geöffnet hat. So kann es „the one before that“ zuordnen.

Du kannst auch Fragen zum aktiven Fenster stellen. Auf einer Seite mit mehreren Angeboten kannst du etwa fragen „Which one is cheapest?“ Wenn Mousify die Produktnamen und Preise lesen kann, zeigt es die Antwort in einem kleinen Fenster an. Das Fenster lässt sich frei verschieben. Auch auf gesprochene Fragen antwortet Mousify schriftlich.

## Was Mousify auf dem Bildschirm erkennt

Über die Bedienungshilfen von macOS erstellt Mousify eine Textbeschreibung des aktiven Fensters. Darin stehen etwa ein Dateiname im Finder, die Beschriftung einer Schaltfläche und die Position eines Textfelds. Jedes Element bekommt eine Nummer. Anhand dieser Nummer kann das Modell eine Schaltfläche auswählen.

Mousify versucht zunächst, die Schaltfläche über die Bedienungshilfen zu betätigen. Ein schwarzer Pfeil mit weißem Rand bewegt sich zum Ziel, damit du die einzelnen Schritte verfolgen kannst. Muss die App einen Mausklick simulieren, setzt sie deinen Mauszeiger anschließend an die ursprüngliche Stelle zurück.

Das Verfahren hat Grenzen. Mousify kann ein Foto anhand des Dateinamens und des Datums finden, ohne den Bildinhalt zu kennen. Zeichnet eine andere App ihre Schaltflächen selbst und liefert keine Beschriftungen, kann Mousify sie unter Umständen nur schwer auseinanderhalten.

## Wann fragt die App nach?

Über das Schildsymbol kannst du zwischen vier Stufen wählen. In der Voreinstellung **Balanced** fragt Mousify nach deiner Zustimmung, wenn es erkennt, dass es etwa eine Nachricht verschicken oder eine Datei verschieben oder löschen soll. Bei **Careful** fragt es auch vor dem Speichern oder Schließen eines Fensters nach.

Hat Mousify die falsche Datei ausgewählt, kannst du den Vorgang mit der rechten `⌥`-Taste oder der Stopptaste im Fenster unterbrechen. Gib beim nächsten Versuch zum Beispiel einen Teil des Dateinamens oder eine Uhrzeit an.

## Welche Daten verlassen den Mac?

Laut [Projektdokumentation](https://github.com/Alhamou/mousify#privacy) sendet Mousify während der Spracheingabe deine Stimme sowie eine Textbeschreibung des Fensters an Google oder OpenAI. Welcher Anbieter die Daten erhält, hängt vom gewählten Modell ab. Du verwendest deinen eigenen API-Schlüssel. Dabei können Kosten entstehen.

Die Beschreibung kann Dateinamen und Nachrichten enthalten. Wenn du Mousify bittest, eine Seite zu lesen, kann die App auch Text außerhalb des sichtbaren Ausschnitts abrufen. Das solltest du bei vertraulichen Dokumenten berücksichtigen.

## Installation und erster Sprachbefehl

Lade die DMG-Datei von [GitHub Releases](https://github.com/Alhamou/mousify/releases/latest) herunter und zieh Mousify in den Ordner „Programme“. Die App läuft auf Macs mit Apple-Chip ab macOS 14. Richte nach der Anleitung im Repository einen API-Schlüssel für Gemini oder OpenAI ein und erlaube den Zugriff auf Mikrofon und Bedienungshilfen.

Sag zum Ausprobieren „Open Notes“ und anschließend „Type a shopping list“. Am Pfeil und im kleinen Fenster kannst du verfolgen, wo der Text landet. Emad Alhamou veröffentlicht den [Swift-Quellcode](https://github.com/Alhamou/mousify) unter der MIT-Lizenz.

<!-- faq -->
## Häufige Fragen

### Welche Sprachen versteht Mousify?

Mousify versteht Englisch und Arabisch, auch syrische Ausdrücke wie „سكّرها“ (schließ sie) und „اللي بعدها“ (die nächste). Die Sprache der Benutzeroberfläche kannst du in der Menüleiste wählen.

### Kann ich einen Befehl eintippen?

Ja. Klick auf das Tastatursymbol im Fenster, gib deinen Auftrag ein und drück die Eingabetaste. Die Antwort erscheint im selben Fenster.

### Funktioniert Mousify offline?

Die App braucht eine Internetverbindung und einen eigenen API-Schlüssel. Über das Schildsymbol kannst du zwischen Gemini Live, Gemini Flash und OpenAI Realtime wechseln.

### Wie unterscheidet sich Mousify von Haki?

[Haki](/de/articles/haki/) fügt deine gesprochenen Worte als Text an der Cursorposition ein. Mousify versteht sie als Auftrag. Es kann eine App öffnen und darin schreiben oder eine Frage zum aktiven Fenster beantworten.
