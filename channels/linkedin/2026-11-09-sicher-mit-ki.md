# LinkedIn Post - Sicher mit KI: immo-gate

**Eigene Seite:** keine — Statement-Post, Fortsetzung von `2026-10-25-agent-kreditkarte-firewall.md`
**Beitragstyp:** Praxisbeitrag
**Status:** veröffentlicht (vom Autor am 01.12.2026 bestätigt, Datum und Link nicht erfasst)
**Strang:** B — Verlässlicher Einsatz von Sprachmodellen
**Bild:** `channels/assets/2026-11-09-sicher-mit-ki/sicher-mit-ki--li-4x5.png`

## Post-Text (Copy & Paste)

```
„Den Namen der Kundin sieht die KI nie.“

Vor zwei Wochen ging es hier um den KI-Agenten mit Kreditkarte. Mein Vorschlag damals: eine Firewall in klassischem Code zwischen Agent und Konto.

Inzwischen habe ich so eine Firewall gebaut, für ein Immobilienbüro. Makler schreiben dort mit Claude Exposés und Lagebewertungen. Wir nennen die Firewall immo-gate.

immo-gate macht mehr als Namen verstecken:

→ Nur immo-gate kennt die Schlüssel zu CRM, Ablage und Website.
→ Die KI liest nur Objekte, für die der Makler zuständig ist. Und nur eine begrenzte Zahl pro Tag.
→ Namen und Adressen von Kunden werden zu Platzhaltern, bevor ein Modell sie sieht. Die echten Werte setzt immo-gate ein, ohne KI.
→ Vor jedem Schreiben sucht ein kleines Modell auf dem eigenen Server nach Personennamen. Ein Fund heißt: abgelehnt.
→ Geschrieben wird erst nach Bestätigung, mit Ziel, Feld und Unterschied zum alten Text. Eine Bestätigung gilt für genau einen Aufruf.
→ Ohne Eintrag im Protokoll kein Zugriff. Das Protokoll kann nur wachsen, das erzwingt das Betriebssystem.

Die KI bekommt zusätzlich Anleitungen. Aber Anleitungen sind Empfehlungen. Die Regeln stehen in immo-gate, außerhalb ihrer Reichweite.

Was würden Sie noch in immo-gate packen?

#KI #KIAgenten #Datenschutz #ITSicherheit #SystemsEngineering
```

## Bild

Praxisfall „Den Namen der Kundin sieht die KI nie.“: immo-gate steht zwischen Büro und KI, am Beispiel einer Lagebewertung. Links echte Daten, rechts Platzhalter, die Maklerin gibt im immo-cockpit frei. Consulting-Grün, Vorlage praxisfall.
Ausgangsfassung, Render-Befehl und Alt-Text: `channels/assets/2026-11-09-sicher-mit-ki/recipe.json`.

## Validierung

- Zeichen gesamt: 1.294 (optimal: 1.300–1.600)
- Hook: Titel des Bilds als Zitat (40 Zeichen, max. 140)
- Hashtags: 5 (optimal: 3–5)
- Kein Link: Der Artikel zum MCP-Server hing schon am Vorgänger-Post

## Belege

Jeder Punkt ist eine Anforderung im Systemmodell `immo-infra/docs/graph/immo-infra.graph.json` mit Test und steht im Code von `immo-gate` (Stand 0.17.1).

- Schlüssel nur im Gate: `FUNC-ressource-zugreifen`
- Nur zuständige Objekte: `REQ-umfang-nur-freigegeben`, `REQ-zustaendigkeit-frisch` (Stand höchstens 15 Minuten alt)
- Begrenzte Zahl pro Tag: `REQ-lesegrenze-je-person`, `src/gate/anfrage-pruefen.ts`
- Platzhalter, Werte ohne KI: `REQ-platzhalter-in-antwort`, `FUNC-werte-einsetzen`, `src/gate/antwort-begrenzen.ts`
- Namen mit kleinem Modell: `REQ-namen-erkennen` (GLiNER auf dem VPS), `immo-gate/namen/`, `immo-infra/vps/namen.sh`
- Bestätigung je Aufruf: `REQ-bestaetigung-vom-gate`
- Ohne Protokoll kein Zugriff, nur anhängen: `REQ-ohne-protokoll-kein-zugriff`, `REQ-protokoll-unveraenderbar` (chattr, `vps/units/immo-gate-protokoll-pflege.service`)
- Nicht genannt, weil der Post sonst zu lang wird: Mengengrenzen je Lauf und Tag, Pfade normalisieren, knappe Fehlermeldungen ohne Inhalt, Überschreiben nur mit Feldversion.

## Checkliste

- [x] Bild erzeugt, Motiv-Ordner mit `recipe.json` angelegt
- [ ] Post-Text kopiert
- [ ] Bei LinkedIn eingeplant
- [x] Veröffentlicht
- [ ] LinkedIn-URL hier eingetragen
