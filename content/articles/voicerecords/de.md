---
title: Mac-Ton und Mikrofon aufnehmen und den Schnitt vorab hören
short_title: VoiceRecords
seo_title: VoiceRecords für Mac nimmt zwei Tonspuren auf und schneidet sie
description: VoiceRecords speichert Systemton und Mikrofon auf getrennten Spuren. Zoome in die Wellenform, hör den Schnitt vorab und exportiere eine Spur oder den Mix.
kicker: Open-Source-Tool
dek: Mitten im Tutorial suchst du eine Datei und setzt danach noch einmal zum selben Satz an. Mit VoiceRecords hörst du schon vor dem Löschen, wie der Übergang zwischen den beiden Sätzen klingt.
keywords: VoiceRecords, Mac Audio aufnehmen, Systemton, Mikrofon, Wellenform, Audioschnitt, macOS
product_line: Ein quelloffener Audiorekorder für den Mac mit getrennten Spuren für Systemton und Mikrofon und einer Vorschau für jeden Schnitt.
requirements: macOS 15 oder neuer · Apple-Chip oder Intel-Prozessor · Zugriff auf Mikrofon und Systemton · MIT-Lizenz
---

## Zwei Tonspuren in einer Datei

Stell dir vor, du nimmst ein Tutorial zur Tonbearbeitung auf. Im Browser spielst du ein Hörbeispiel ab und erklärst gleichzeitig, worauf man achten soll. Beim Abhören merkst du, dass das Beispiel genau das Wort übertönt, das du betonen wolltest.

VoiceRecords speichert den Ton des Mac und das Signal des Mikrofons auf zwei getrennten Spuren in einer M4A-Datei. Dreh bei der Wiedergabe den Systemton leiser, um deine Erklärung besser zu verstehen. Schaltest du die Mikrofonspur stumm, hörst du das Beispiel für sich allein.

![VoiceRecords mit der Wellenform einer Podcast-Probe und zwei Lautstärkereglern](https://hamou.de/oss/voicerecords/library.png "In diesem Beispiel liegt der Systemton bei 62 % und das Mikrofon bei 90 %.")

## Wo soll der Schnitt beginnen?

Öffne die Aufnahme und wähle **Edit** oder drücke `⌘E`. Ziehe über die Wellenform, um den wiederholten Satz zu markieren. Setze den Zeiger auf das erste Wort, das du entfernen möchtest. Zoome mit dem Mausrad oder mit zwei Fingern auf dem Trackpad hinein. Der Zeitpunkt unter dem Zeiger bleibt beim Zoomen an derselben Stelle. So kannst du den Rand der Markierung bis an den Wortanfang schieben.

Mit **Zoom to Selection** siehst du beide Enden der Auswahl. In der vergrößerten Ansicht kannst du Anfang und Ende in Schritten von einer Hundertstelsekunde verschieben.

![Vierfach vergrößerte Wellenform mit roter Markierung und einer Taste für die Schnittvorschau](https://hamou.de/oss/voicerecords/editor.png "Die Vorschau überspringt die rot markierten 6,48 Sekunden.")

- **Play Selection** spielt den markierten Abschnitt ab. Hör nach, ob du davon noch etwas behalten möchtest.
- **Preview After Cut** setzt bis zu drei Sekunden vor der Schnittstelle ein, überspringt die Auswahl und spielt dann weiter. Fehlt das Ende eines Wortes oder eine natürliche Pause, verschiebe den Rand der Auswahl und hör noch einmal hin.

Die Vorschau lässt die Datei unverändert. Sobald du **Remove** bestätigst, entfernt VoiceRecords denselben Zeitraum aus allen Spuren, auch aus stummgeschalteten. Die App prüft die neue Datei und legt anschließend die ursprüngliche Audiodatei in den Papierkorb.

## Was passiert beim Schließen des Fensters?

Die Aufnahme beginnt mit **Start Recording**. Das rote Symbol in der Menüleiste zeigt an, dass die Aufnahme auch bei geschlossenem Fenster weiterläuft. Während einer Pause ist es orange. Nach dem Stoppen und Speichern wird es wieder blau.

![Aufnahmefenster mit Zeitangabe, Pause- und Stopptaste und beiden Pegelanzeigen](https://hamou.de/oss/voicerecords/recording.png "Der blaue Balken zeigt den Systemton, der orange den Mikrofonpegel.")

Standardmäßig liegen die Aufnahmen lokal unter `~/Music/VoiceRecords`. In den Einstellungen kannst du Ordner, Aufbewahrungsdauer und Speicherlimit ändern. Mit einem Stern schützt du eine Aufnahme vor dem automatischen Löschen.

## VoiceRecords herunterladen

Lade die DMG-Datei von [GitHub Releases](https://github.com/Alhamou/VoiceRecords/releases/latest) herunter, öffne sie und ziehe VoiceRecords in den Ordner Programme. Erlaube bei der Einrichtung den Hintergrunddienst und den Zugriff auf Mikrofon und Systemton. Frage alle Beteiligten, bevor du ein Gespräch aufnimmst.

Emad Alhamou hat VoiceRecords in Swift entwickelt und den [Quellcode auf GitHub](https://github.com/Alhamou/VoiceRecords) unter der MIT-Lizenz veröffentlicht.

<!-- faq -->

## Häufige Fragen

### Kann ich nur meine Stimme exportieren?

Ja. Wähle im Exportmenü die Mikrofonspur, wenn du nur deinen Kommentar verschicken möchtest. Du kannst auch den Systemton einzeln exportieren oder beide Spuren in einer Datei mischen.

### Lädt VoiceRecords meine Aufnahmen hoch?

Aufnahme, Vorschau und Schnitt laufen lokal auf dem Mac. VoiceRecords benötigt dafür weder ein Cloud-Konto noch einen externen Dienst zur Tonbearbeitung.

### Kann ich nur aus der Mikrofonspur einen Abschnitt entfernen?

Damit die Spuren synchron bleiben, entfernt ein Schnitt denselben Zeitraum aus beiden Spuren. Für getrennte Schnitte kannst du die Spuren einzeln exportieren und in einem Mehrspur-Editor bearbeiten.
