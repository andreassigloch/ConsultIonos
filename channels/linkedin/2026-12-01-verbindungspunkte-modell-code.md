# LinkedIn Artikel - SE-Modell und Code: Der Vertrag ist der Treffpunkt

**Eigene Seite:** keine — Zahlen stehen nur hier
**Beitragstyp:** Artikel (LinkedIn → „Artikel schreiben"), kein Beitrag: Text ist länger als 3.000 Zeichen
**Zielgruppe:** KI-interessierte Führungskräfte und Architekten, die ihren Teams Lösungen zeigen wollen. Keine Fachbegriffe aus der Softwareentwicklung ohne Erklärung.
**Status:** veröffentlicht am 01.12.2026
**LinkedIn:** https://www.linkedin.com/feed/update/urn:li:activity:7533493530648981504/
**Strang:** A — Struktur und Grundierung vor Statistik (Ankerpost)
**Cover:** `channels/assets/2026-12-01-verbindungspunkte/verbindungspunkte--li-16x9.png` (1920×1080), Alt-Text in `recipe.json`
**Teaser danach:** `2026-11-28-struktur-in-zahlen.md` (Beitrag, erst nach diesem Artikel)

## Einfügen in LinkedIn

1. „Artikel schreiben" → Cover hochladen.
2. Titel ins Titelfeld kopieren.
3. Text unten aus der Markdown-Vorschau kopieren (nicht aus dem Quelltext), dann bleiben Überschriften, Fett und Listen erhalten.
4. Beim Veröffentlichen fragt LinkedIn nach einem Begleittext, Vorschlag unten.
5. Den Abschnitt „Intern" am Ende nicht mitkopieren.

## Titel

SE-Modell und Code: Der Vertrag ist der Treffpunkt

## Artikeltext

Andreas Graf schreibt in seinem Artikel „Model Driven Software“: Nutze das Sprachmodell, um den Generator zu schreiben, nicht als Generator. Das war der Anstoß, an meiner eigenen Anwendung zu messen, ob sich Code aus dem Modell erzeugen lässt. Das Ergebnis war ein anderes als erwartet.

**Kurze Antwort:** Der Versuch hat gezeigt, wo mein Modell die Schnittstellen zu ungenau beschreibt. Jetzt erzeuge ich aus dem Modell eine genaue, maschinenlesbare Schnittstellenbeschreibung und lasse daraus Prüfungen generieren. Sie laufen bei jeder Änderung und finden Fehler auf beiden Seiten: Code, der seinen Vertrag nicht einhält, und Stellen, an denen das Modell Lücken hat.

### Der Aufbau

Meine Spezifikation liegt als Systemmodell vor: welche Funktionen es gibt, welche Daten zwischen ihnen fließen und welche Anforderungen gelten. Zu jedem Datenfluss gehört ein Vertrag. Er legt maschinenlesbar fest, welche Daten in welcher Form übergeben werden, zum Beispiel: eine Liste von Namen, keiner davon leer. Den Code schreibt ein KI-Agent auf Basis dieser Spezifikation.

Drei Stellen kamen in Frage, an denen das Modell den Code festlegen könnte. Ich nenne sie Verbindungspunkte zwischen Modell und Realisierung:

1. **Das Gerüst:** welche Dateien es gibt, wie die Teile verbunden sind und wie jede Funktion aufgerufen wird.
2. **Der Vertrag** an jeder Schnittstelle.
3. **Der Algorithmus**, also die eigentliche Logik. Den schließt schon Graf aus, zu Recht: Ließe er sich aus dem Modell erzeugen, wäre das Modell bereits der Code.

### Das Gerüst zu erzeugen lohnt nicht

Das Gerüst macht in meinen Modulen etwa 13 Prozent des Codes aus. Ein Generator dafür spart wenig.

Deutlicher war das Ergebnis bei der Frage, wie eine Funktion aufgerufen wird. Der Generator traf den vorhandenen, funktionierenden Code an null von zwölf Stellen. Er hat dabei nicht schlecht gearbeitet. Er musste Dinge entscheiden, die im Modell nicht stehen, zum Beispiel Reihenfolge und Namen der Eingaben. Ein Generator, der so etwas entscheidet, schreibt vor, statt abzuleiten.

### Der Kernpunkt: bessere Anforderungen an die Schnittstelle

Damit änderte sich die Frage. Nicht mehr: Wie erzeuge ich den Code? Sondern: Was muss das Modell über eine Schnittstelle sagen, damit eine Maschine den Code dagegen prüfen kann?

Die Antwort waren neue Regeln für das Modell. Zwei Beispiele:

- Der Vertrag am Eingang beschreibt alles, was eine Funktion bekommt, nicht nur einen Teil davon.
- Ein Fehlerfall bekommt einen eigenen Vertrag.

Aus dem so geschärften Modell erzeuge ich jetzt eine genaue Schnittstellenbeschreibung. Sie hält für jede Funktion fest, was sie bekommt und was sie liefert. Ein Prüfwerkzeug vergleicht den Code damit. Wie der Agent den Code schreibt, bleibt ihm überlassen. Ob er die Zusage einhält, prüft die Maschine deterministisch.

Die Beschreibung berührt den Code nicht und wird bei jedem Testlauf neu aus dem Modell erzeugt und mit der gespeicherten Fassung verglichen. Weicht sie vom Modell ab, fällt das sofort auf.

Die Funde nach der Einführung lagen auf beiden Seiten:

1. **Im Modell:** Fünf Datenflüsse hingen am falschen Vertrag. Bei drei weiteren widersprach die Richtung im Modell dem Code.
2. **Im Code:** 43 Funktionen hielten ihren Vertrag nicht ein.

Der Versuch, Code zu erzeugen, hat also vor allem das Modell verbessert.

### Die Prüfung der Verträge zu erzeugen lohnt

Den Vertrag schreibe ich ohnehin, er gehört zur Spezifikation. Ein Generator ohne KI erzeugt daraus Tests. Er probiert gültige Daten und gezielt falsche, etwa ein fehlendes Feld oder eine negative Anzahl. Aus vier Zeilen Vertrag werden so dreizehn Testfälle. Im Bestand sind es über 5.000, von Hand gepflegt wird davon keiner.

Ob diese Tests greifen, habe ich mit 48 absichtlich eingebauten Fehlern gemessen. Die erzeugten Tests fanden 44, die Tests des KI-Agenten 27. Keinen einzigen Fehler fand nur der Agent.

Wichtiger als die Quote: Was die erzeugten Tests nicht finden, ließ sich vorher sagen und damit gezielt ergänzen. **Was eine deterministische Prüfung nicht sieht, lässt sich angeben. Was eine KI beim nächsten Lauf übersieht, weiß niemand vorher.**

### Was heißt das für Teams, die mit KI entwickeln?

Die naheliegende Idee ist: Das Modell erzeugt den Code, die KI füllt die Lücken. Das spart wenig.

Gelohnt hat sich die Umkehrung. Die KI schreibt den Code frei, das Modell liefert die Zusagen, und eine Maschine prüft sie bei jeder Änderung. Daraus folgen zwei Empfehlungen:

1. **In die Schnittstellenbeschreibung investieren.** Sie gehört ohnehin zur Spezifikation. Nicht nur für Code.
2. **Prüfungen erzeugen lassen, keinen Produktcode.** Sie bleiben gültig, egal wer den Code später ändert, Mensch oder Agent.

Als Merksatz: **Ein Verbindungspunkt lohnt, wenn er ohnehin zur Spezifikation gehört und eine Maschine gegen ihn prüfen kann.**

Wo verbindet ihr Modell und Code, und was hat es euch gebracht?

*Dazu gibt es theoretischen Hintergrund: Die Idee, Schnittstellen als Vertrag zu beschreiben, stammt von Bertrand Meyer. Er nannte sie „Design by Contract“: Object-Oriented Software Construction, Prentice Hall, 1988.*

\#MBSE #SystemsEngineering #KI #FitForAI #Softwarearchitektur

## Begleittext beim Teilen (Copy & Paste)

```
SE-Modell und Code: Der Vertrag ist der Treffpunkt

Kurze Antwort: Die Investition in gute Schnittstellenbeschreibungen hat Modell und Code verbessert und die Drift zwischen beiden verringert.

Wo verbindet ihr Modell und Code, und was hat es euch gebracht?

#MBSE #SystemsEngineering #KI #FitForAI #Softwarearchitektur
```

## Intern — nicht veröffentlichen

### Offene Frage: Ist das mehr als Parser, Testgeneratoren, Linter und CI?

Einschätzung, noch nicht geprüft:

- **Werkzeuge:** kein Unterschied. Tests aus Schemas erzeugen, Typprüfer, Linter und CI-Läufe sind Stand der Technik.
- **Quelle der Vorgabe:** Linter prüfen Code gegen Regeln über Code. Testgeneratoren prüfen Code gegen eine Schnittstellenbeschreibung, die meist neben dem Code gepflegt wird. Hier kommt die Vorgabe aus dem Systemmodell, aus Flüssen, die mit Funktionen und Anforderungen verbunden sind.
- **Folge:** Dieselben Werkzeuge finden auch Fehler im Modell: fünf Flüsse am falschen Vertrag, drei falsche Aufrufrichtungen. Das meldet kein Linter.
- **Ergebnis:** Der Mehrwert liegt in der Drift zwischen Modell und Realisierung. Das ist die These aus dem Skalierungsartikel vom 25.11.2026.

Vor einer Veröffentlichung zu klären: Vergleich mit konkreten Werkzeugen, die aus API-Beschreibungen Tests erzeugen, und mit Werkzeugen, die Modell und Code abgleichen.

### Zahlen, die im Artikel nicht mehr stehen

- Gerüstanteil: Median 13,4 Prozent, gemessen an drei Modulen mit 6.120 Codezeilen; Algorithmus 61 bis 84 Prozent.
- Funktionsköpfe: 0 von 12 Übereinstimmungen, nach geänderten Regeln 3 von 12.
- Richtung der Flüsse: 3 von 79 widersprachen dem Code.
- Generator: 1.169 Zeilen, 71 Testdateien, 5.130 Prüffälle, 16.120 Zeilen Testcode.
- 48 eingebaute Fehler: 17 fand nur der Generator, 4 keine Seite. Pflichtfeld wird freiwillig: Generator 16 von 16, Agent 2 von 16.
- Abgleich der Auswahllisten: 0 von 2 vorher, 2 von 2 nachher; im Bestand tragen 53 von 105 Vertragstests diesen Fall.
- Projektübergreifend: 38 Modelle, 10 mit gebundenem Vertrag, 336 Flüsse — 86 passen, 99 passen nicht, 64 offen, 87 nicht prüfbar.
- Fehlt noch: die dritte neue Modellregel.
