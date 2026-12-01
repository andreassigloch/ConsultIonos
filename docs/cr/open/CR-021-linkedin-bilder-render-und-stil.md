# CR-021 — LinkedIn-Bilder: Render-Weg festlegen, Corporate Style definieren

**Status:** offen
**Erstellt:** 2026-10-22
**Typ:** feat

## Problem

Für LinkedIn-Bilder gibt es drei Render-Wege nebeneinander, keiner ist festgelegt:

| Weg | Ort | Ergebnis |
|---|---|---|
| Fal.ai Flux Schnell | `ops/jobs/linkedin/generate-image.ts` (`npm run linkedin:image`) | nie gelaufen: kein `FAL_API_KEY` in `.env`, kein Bild im Repo stammt von Fal.ai, kein Test; `prepare.ts` überspringt den Schritt ohne Key stillschweigend |
| ChatGPT-Bild per Prompt, von Hand | — | Text korrekt, Stil frei interpretiert |
| HTML → Playwright-Screenshot | `ops/jobs/og-image.mjs`, `channels/assets/2026-10-22-klarheit-ste/` | Text und Stil exakt, reproduzierbar |

Die zwei Vorlagen in `channels/assets/_vorlagen/` liegen nur als PNG vor. Ihre Erzeuger-Datei
fehlt, also kann niemand ein neues Bild im selben Stil ableiten.

**Testfall 2026-10-22, Post „Klarheit!“:** ChatGPT bekam einen Prompt mit Farben, Schrift,
Positionen und „no illustrations, no logos“. Ergebnis:
- Alle Texte buchstabengetreu.
- Blauer Neon-Hintergrund statt Schwarz/Oliv, Netzwerk-Illustration trotz Verbot.
- Der Beispielsatz steht zweimal im Bild.
- Kein Logo, keine Fußzeile.

Derselbe Inhalt als HTML mit Playwright: ein Durchlauf, Stil der Statement-Vorlage, Logo
eingebaut, per Befehl in `recipe.json` reproduzierbar.

## a) Render-Weg festlegen

Entscheidung durch Andreas, Vorschlag:

1. **Grafiken mit Text** (Statement, Vorher/Nachher, Karussell): Claude schreibt HTML, Playwright
   rendert. Kein Bild-LLM.
2. **Illustrationen ohne Text** (Blog-Titelbilder): ein Bild-LLM. Kandidaten: Fal.ai Flux
   (vorhanden), ChatGPT-Bild. Auswahl nach einem Vergleich mit 3 Motiven.
3. Der nicht gewählte Weg wird gelöscht, samt `npm`-Script und API-Key-Eintrag.

## b) Corporate Style für LinkedIn-Bilder

1. **Tokens** aus `og-image.mjs` und den Vorlagen festschreiben: Hintergrund `#151515`,
   Akzent `#9baa47`, Text `#ffffff` / `#cbd5e1`, Nebentext `#8a8a8a`, Poppins 400/600,
   Rand 72 px, Fußzeile mit Logo links und Domain rechts.
2. **Layouts als HTML-Vorlagen** in `channels/assets/_vorlagen/`: Statement, Praxisfall,
   Vorher/Nachher. Je Vorlage ein PNG als Muster. Die Karussell-Seite folgt in einem eigenen CR.
3. **Ein Render-Script** `npm run linkedin:bild <html>` für 1080×1350; `og-image.mjs` nutzt
   denselben Kern.
4. Abschnitt „Begleitbild" im Skill `.claude/skills/linkedin-post/SKILL.md` und
   `channels/README.md` auf den festgelegten Weg umstellen.

## Akzeptanzkriterien

- Ein Weg je Bildart dokumentiert, alle anderen Wege gelöscht (grep findet keinen Aufruf).
- Jede Vorlage rendert per `npm run linkedin:bild` ohne Netzwerkzugriff in 1080×1350.
- Das Bild `2026-10-22-klarheit-ste` rendert aus der Vorher/Nachher-Vorlage pixelgleich oder
  bewusst angepasst neu.
- Skill und `channels/README.md` beschreiben nur den festgelegten Weg.

## Dateien (geplant, max. 10)

1. `ops/jobs/linkedin/render-bild.mjs` — neu
2. `ops/jobs/og-image.mjs` — auf gemeinsamen Kern umstellen
3. `ops/jobs/linkedin/generate-image.ts` — löschen oder behalten, je nach a)
4. `channels/assets/_vorlagen/statement.html` — neu
5. `channels/assets/_vorlagen/vorher-nachher.html` — neu
6. `channels/assets/_vorlagen/praxisfall.html` — neu
7. `package.json` — Script
8. `.claude/skills/linkedin-post/SKILL.md`
9. `channels/README.md`
10. diese CR
