# LinkedIn Artikel - Wo endet die Skalierung des KI-Einsatzes im MBSE?

**Eigene Seite:** keine
**Beitragstyp:** Artikel (LinkedIn → „Artikel schreiben“), kein Beitrag: Text hat ~4.000 Zeichen, Beitrag erlaubt 3.000
**Status:** veröffentlicht am 25.11.2026 (Datum laut LinkedIn-Export `quelltext.md`; vom Autor am 01.12. bestätigt, Link nicht erfasst)
**Strang:** A — Struktur und Grundierung vor Statistik
**Cover:** `channels/assets/2026-11-25-skalierung-ki-mbse/cover-1920x1080.png` (1920×1080, passt für Artikel-Cover)
**Quelltext:** `channels/assets/2026-11-25-skalierung-ki-mbse/quelltext.md`

## Einfügen in LinkedIn

1. „Artikel schreiben“ → Cover hochladen.
2. Titel ins Titelfeld kopieren.
3. Text unten aus der Markdown-Vorschau kopieren (nicht aus dem Quelltext), dann bleiben Überschriften, Fett und Listen erhalten.
4. Beim Veröffentlichen fragt LinkedIn nach einem Begleittext, Vorschlag unten.

## Titel

Wo endet die Skalierung des KI-Einsatzes im Model-Based Systems Engineering?

## Artikeltext

Diese Frage kam in einem kurzen Austausch zum Thema KI und SE auf.

**Kurze Antwort:** Die Grenzen sind dieselben wie bei Menschen: Abstraktion der Komplexität und Konsistenz des Modells zur Wirklichkeit. Aber KI macht das Erzeugen billig und lässt Modelle und Realisierung noch schneller auseinanderdriften. Skalieren kann nur, wer das Prüfen genauso automatisiert wie das Erzeugen.

### Was gleich bleibt

Wenn ich die Komplexität meines Produkts nicht mehr über Abstraktionsebenen beherrschen kann, habe ich ein Koordinationsproblem. Das gilt für ein Team aus Menschen genauso wie für eine Flotte von Agenten. Dasselbe passiert, wenn in Teilen des Projekts die Regeln auseinanderlaufen oder die Realisierung nicht mehr zum Modell passt. Im Ergebnis sind das die wohlbekannten Schnittstellen und Integrationsprobleme in komplexen Projekten und Produkten.

Die Gegenmaßnahmen sind auch die bekannten: Blackboxes und Whiteboxes, klare Schnittstellen, regelmäßige Abgleiche.

### Wo KI das Problem verschiebt

1. **Der Engpass ist das Prüfen, nicht das Erzeugen.** Bei Menschen begrenzt der Kommunikationsaufwand. KI erzeugt Artefakte fast ohne Kosten, das Prüfen bleibt teuer. Die eigentliche Grenze ist, wie viel ich prüfen kann.
2. **Drift wird schneller und leiser.** Ein Mensch merkt meist, wenn er unsicher ist. KI füllt Lücken plausibel auf und erzeugt so eine Konsistenz, die nur scheinbar besteht. Je mehr erzeugt wird, desto schneller wächst die Drift.
3. **KI hat kein implizites Wissen.** Menschen tragen Kontext über Jahre mit. Ein Agent startet jede Sitzung neu. Was nicht explizit modelliert ist, existiert für ihn nicht. Das zwingt zu Struktur, und genau darin liegt auch die Chance.
4. **Fehler treten gebündelt auf.** Ein Team aus Menschen hat unterschiedliche blinde Flecken. Zehn Agenten auf demselben Modell haben dieselben. Redundanz schützt hier weniger, als man denkt.
5. **Das Kontextfenster wird zur Schnittgrenze.** Ein Systemausschnitt muss in den Kontext eines Agenten passen. Abstraktionsebenen sind damit nicht mehr nur eine kognitive, sondern auch eine technische Größe.

### Was zu den klassischen Gegenmaßnahmen dazukommt

- **Regeln, die eine Maschine prüfen kann.** Regeln als Constraints im Modell statt als Prosa, damit die Prüfung mit der Erzeugung mitwächst.
- **Ein unabhängiger Prüfer.** Ein deterministischer Validator oder ein anderes Modell. Die Unabhängigkeitsforderung aus der funktionalen Sicherheit gilt auch hier.
- **Rückverfolgbarkeit als laufende Prüfung.** Die Abgleiche laufen ständig mit, nicht erst beim Review-Meilenstein.
- **Formale Schnittstellenverträge.** Eine Blackbox funktioniert nur, wenn der Vertrag nichts offenlässt, was ein Agent hinzuerfinden könnte.

### Was heißt das für ein Unternehmen?

Die Softwareentwicklung erlebt das gerade: KI findet Sicherheitslücken schneller, als Menschen sie prüfen und beheben können. Wer als „Human in the Loop“ eingeplant ist, wird von der Menge überrollt. Genau diese Grenze erreicht MBSE als Nächstes.

KI nicht zu nutzen ist trotzdem keine Option, wenn der Wettbewerb es tut. Wer aber mit unklaren Prozessen, Regeln und Daten startet, zieht die Grenze der Beherrschbarkeit noch enger. Die KI verstärkt dann vor allem das vorhandene Chaos.

Die gute Nachricht: Altlasten aufzuräumen ist mit KI-Hilfe so einfach und günstig wie nie. Implizites Wissen explizit machen, Regeln aus dem Bestand herausarbeiten, Modell und Realität wieder zusammenbringen. Manche nennen das Reverse Engineering. Ich nenne es **Fit-For-AI**.

Erst die Struktur, dann die KI. Wer jetzt aufräumt, kann später skalieren.

Wo seht ihr die Grenze in euren Projekten: beim Abstrahieren, Prüfen oder Abgleichen?

\#MBSE #SystemsEngineering #KI #INCOSE #FitForAI

## Begleittext beim Teilen (Copy & Paste)

```
Wo endet die Skalierung von KI im Model-Based Systems Engineering?

Kurze Antwort: Skalieren kann nur, wer das Prüfen genauso automatisiert wie das Erzeugen.

Wo seht ihr die Grenze in euren Projekten: beim Abstrahieren, Prüfen oder Abgleichen?

#MBSE #SystemsEngineering #KI #INCOSE #FitForAI
```
