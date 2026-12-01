# LinkedIn Post - Das Blatt Papier als Test für das Systemmodell

**Eigene Seite:** keine — Statement-Post, kein Artikel zum Thema vorhanden
**Beitragstyp:** Praxisbeitrag
**Status:** veröffentlicht (vom Autor am 01.12.2026 bestätigt, Datum und Link nicht erfasst)
**Strang:** A — Struktur und Grundierung vor Statistik (Needs-Frage 23)
**Bild:** `channels/assets/2026-11-01-blatt-papier/blatt-papier--li-4x5.png`

## Post-Text (Copy & Paste)

```
„Kann mir nicht mal einer auf einem Blatt Papier sagen, wie das Ding funktioniert?“

Diesen Satz höre ich oft, von Chefs oder Anwendern. Wir haben hunderte Seiten Spezifikation, aber selten das eine Blatt.

Letzte Woche habe ich so ein Blatt gebaut, für ein System, über das ein Immobilienbüro mit KI arbeitet. Drei Funktionen, drei Beteiligte. Der Makler beauftragt die KI und gibt ihre Ergebnisse frei. Der Admin richtet ein. Ein Zeitplan startet Läufe ohne Person. Was die KI tut, landet als Vorschlag in einem Cockpit und im Protokoll.

Die erste Fassung zeichnete die KI "aus dem Gedächtnis". Sie sah gut aus und war falsch: Claude hing am falschen Kasten. Ein Blick in den Model Viewer zeigte es. Der Makler spricht über Claude direkt mit immo-gate, dem Wächter vor allen Daten.

Eigentlich müsste man so etwas aber doch direkt aus einem System Modell, dass mir die LLM sowieso im Hintergrund für dieses Projekt erstellt hat, fast "mechanisch" erzeugen lassen?

Funktionierte auch. Im Modell stehen 210 Anforderungen und 32 Funktionen. Das Blatt zeigt drei, gelesen aus der obersten Ebene. Die KI macht es dann schön und übersetzt in Kundensprache.

Für mich ist das "Eine Blatt Papier" deshalb ein Test für das Modell. Liefert das Modell das Blatt nicht, fehlt ihm wahrscheinlich eine Abstraktionsebene. Dann ist es nicht fertig, egal wie viel Spezifikation darin enthalten ist.

Liefert Ihr Modell dieses Blatt?

Für die Mutigen:

npx @sigloch/graphcode init

Installiert den Graphcode Harness und den Model Viewer dazu. Modellieren im Chat. 

#SystemsEngineering #MBSE #KI
```

## Bild

Funktionssicht Ebene 1 aus dem Systemmodell: drei Funktionen, vier Beteiligte, die Flüsse zwischen ihnen. Titel „Wie funktioniert das Ding?“, Consulting-Grün.
Ausgangsfassung, Render-Befehl und Alt-Text: `channels/assets/2026-11-01-blatt-papier/recipe.json`.

## Validierung

- Zeichen gesamt: 1.581 (optimal: 1.300–1.600)
- Hook: das Zitat in der ersten Zeile (83 Zeichen, max. 140)
- Hashtags: 3 (optimal: 3–5)
- Kein Link: kein passender Artikel

## Belege

- GVE-Screenshot der Ebene 1 (Netz, FUNC, Stand 2026-11-09, 3 Funktionen, 4 Akteure, 15 Kanten): `channels/assets/2026-11-01-blatt-papier/blatt-papier--gve-ebene1.png`
- „Claude hing am falschen Kasten“: Entwurf vom 2026-11-09 mit Claude als eigenem Kasten neben dem Gate und „beauftragt“ am Rand von „Aufgabe ausführen“. Korrigiert nach dem GVE-Screenshot der Ebene 2: KI-Client → „Auf Ressourcen zugreifen“, „Modell aufrufen“ nur an „Anwendung rechnen“.
- 210 Anforderungen (REQ) und 32 Funktionen (FUNC) in `immo-infra/docs/graph/immo-infra.graph.json`, gezählt am 2026-11-09.
- GVE-Screenshot mit aufgeklapptem „Task ausführen“ (Ebene 2, 12 Knoten, 21 Kanten): `channels/assets/2026-11-01-blatt-papier/blatt-papier--gve-ebene2-task.png`
- Abweichung Bild ↔ Modell: Die Akteure KI-Client und Freigeber sind im Bild eine Person, „Makler“. Die Kanten sind zu beschrifteten Pfeilen zusammengefasst.
- „Aufgabe ausführen“ ist im Bild aufgeklappt, mit 2 von 5 Teilfunktionen: Gate = „Auf Ressourcen zugreifen“, Claude = „Anwendung rechnen“ + „Modell aufrufen“. Weggelassen: „Lauf ausführen“, „Läufe zeigen und starten“.
- Namen im Bild: „Tracking & Release“ heißt immo-cockpit, weil 3 von 4 Teilfunktionen im Modul Cockpit liegen; nur „Aktivitäten protokollieren“ liegt im Gate. Das Gate heißt immo-gate. Es ersetzt Kundennamen durch Platzhalter (Pseudonymisierung, `FUNC-antwort-begrenzen`) und setzt sie ohne KI wieder ein (`FUNC-werte-einsetzen`).
- Zwei Claudes: links Claude Desktop beim Makler (`ACTOR-ki-client`, ruft „Auf Ressourcen zugreifen“ direkt), rechts Claude headless in Läufen (`FUNC-modell-aufrufen`, `claude -p`; „Anwendung rechnen“ erreicht Daten nur über das Gate). **Lücke im Modell:** Dass auch der headless Claude seine Skills von immo-gate bekommt, steht in keiner Anforderung; `REQ-skills-je-rolle` nennt nur Claude Desktop und claude.ai. Bewusste Abweichung im Bild; im Modell als `ITEM-2026-1280` (immo-infra) erfasst: Der headless Claude soll Skills und Daten ausschließlich über immo-gate beziehen.
- Aufträge vom lokalen Claude enden an immo-gate, weil der KI-Client im Modell direkt „Auf Ressourcen zugreifen“ aufruft. „Ins Protokoll“ zeigt im Bild von immo-cockpit nach Betrieb. Im Modell läuft der Fluss umgekehrt, von Betrieb nach Tracking & Release („Sicherung ins Protokoll“, „Prüfergebnis ins Protokoll“). Bewusste Abweichung, Entscheidung 2026-11-09.
- Bild: Ebene 1 aus `immo-infra/docs/graph/immo-infra.graph.json` (Stand 2026-11-09), Wurzel-Funktionen Task ausführen, Tracking & Release, Betrieb. Ein Fluss weggelassen: Betrieb → Task ausführen („Einstellung schreiben“).
- Das Blatt: privates Artefakt „Sigloch Infrastruktur-Gesamtbild“ (immo-infra). Nicht verlinken: Es nennt VPN, Rollen und Ablagen.
- Die Rechnung ist von Hand. Das Einklappen der Abfragen gibt es nicht als Werkzeug, `CR-GVE-386` ist verworfen.

## Checkliste

- [x] Bild erzeugt, Motiv-Ordner mit `recipe.json` angelegt
- [ ] Post-Text kopiert
- [ ] Bei LinkedIn eingeplant
- [x] Veröffentlicht
- [ ] LinkedIn-URL hier eingetragen
