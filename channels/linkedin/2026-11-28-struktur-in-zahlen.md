# LinkedIn Beitrag - Zwei Testsätze, eine Spezifikation

**Eigene Seite:** keine — kein Blogartikel, die Zahlen stehen nur hier
**Beitragstyp:** Praxisbeitrag (Post, ~1.600 Zeichen)
**Status:** fertig, nicht veröffentlicht — erst nach dem Artikel vom 01.12. posten (Teaser)
**Strang:** A — Struktur und Grundierung vor Statistik (Thema 6)
**Anschluss:** Zahlen zum Artikel vom 25.11.2026 („Wo endet die Skalierung des KI-Einsatzes im MBSE?")
**Bild:** `channels/assets/2026-11-28-struktur-in-zahlen/struktur-in-zahlen--li-4x5.png` (1080×1350), Alt-Text in `recipe.json`
**Zahlenbasis:** eine einzige — 48 eingebaute Fehler in 20 Verträgen. Keine weiteren Bezugsgrössen in den Text.

## Hook

Zwei Testsätze, eine Spezifikation: einen schrieb mein KI-Agent, einen erzeugte ein Generator. Von 48 Fehlern fand der Agent 27, der Generator 44.

## Beitragstext

Zwei Testsätze, eine Spezifikation: einen schrieb mein KI-Agent, einen erzeugte ein Generator. Von 48 Fehlern fand der Agent 27, der Generator 44.

Letzte Woche habe ich hier geschrieben: Skalieren kann nur, wer das Prüfen genauso automatisiert wie das Erzeugen. Das war eine These. Hier ist die Messung.

Der Aufbau: 20 Schnittstellen meiner Software, jede mit einem Vertrag — der Festlegung, welche Daten sie annimmt. In diese Verträge habe ich 48 Fehler eingebaut, mechanisch nach festen Regeln, die Liste vor dem ersten Durchlauf festgeschrieben. Dann zwei Prüfwege gegen dieselbe Festlegung: die Tests, die mein KI-Agent daraus geschrieben hat, und ein Generator ohne Sprachmodell, der die Prüfungen direkt aus dem Vertrag ableitet.

Die Summe ist 44 zu 27. Wichtiger ist die Aufteilung: **17 Fehler fand nur der Generator. Keinen einzigen fand nur der Agent.** Vier fand keiner von beiden.

Am deutlichsten wird es bei einer Fehlerart: 16-mal habe ich ein Pflichtfeld zu einem freiwilligen gemacht — eine Änderung, die später echte Daten durchlässt, die niemand erwartet. Der Generator bemerkte alle 16. Die Tests des Agenten zwei.

Der Grund ist kein Qualitätsmangel. Der erzeugte Test friert die Struktur des Vertrags ein, ein Bruch macht ihn zwangsläufig rot. Das Sprachmodell dagegen prüft, was es für prüfenswert hielt.

Die Grenze gehört dazu — und was daraus wurde. Eine Fehlerart entging beiden Seiten: ein zusätzlicher erlaubter Wert in einer Auswahlliste. Beim Generator war das vorhersagbar, weil kein Prüffall einen Wert nennen kann, den er nicht kennt. Also war auch klar, was fehlt: der Abgleich gegen eine festgeschriebene Werteliste. Gebaut, nachgemessen, aus 0 von 2 wurden 2 von 2. Offen bleibt ein anderer Fall: Einen der 20 Verträge kann der Generator nicht abdecken, zwei seiner Bedingungen sind aus der Struktur nicht ablesbar.

Das ist für mich der eigentliche Unterschied. Bei der deterministischen Prüfung kann ich sagen, welche Fehlerklasse sie nicht sieht — und daraus ableiten, was zu bauen ist. Beim Sprachmodell weiss niemand vorher, was es beim nächsten Lauf übersieht.

Mein Schluss ist nicht „Sprachmodelle taugen nicht". Er ist: Was sich deterministisch ableiten lässt, soll nicht generiert werden. Das Modell gehört dorthin, wo Urteil nötig ist — und das sind weniger Stellen, als es beim Bauen gerade scheint.

Wo erzeugt bei euch ein Modell etwas, das sich auch ableiten ließe?

\#MBSE #SystemsEngineering #KI #FitForAI
