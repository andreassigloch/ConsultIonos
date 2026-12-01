---
name: linkedin-post
description: "LinkedIn-Post oder LinkedIn-Artikel erstellen: aus Blog-Artikeln mit linkedinStatus 'planned' oder direkt als Post-Datei, mit Titelbild, Textprüfung und Nacharbeit nach dem Posten. Verwenden bei: LinkedIn-Post erstellen, LinkedIn-Artikel, LinkedIn-Content, nach Artikel-Erstellung, geposted."
allowed-tools: Read, Grep, Glob, Write, Edit, Bash(npm run linkedin:prepare*), Bash(npm run linkedin:post*), Bash(open*), Bash(git mv*), Bash(npx playwright screenshot*)
---

# LinkedIn Post Generator

Generiert LinkedIn-Posts aus Blog-Artikeln mit `linkedinStatus: 'planned'`.

Tonalität, Detailtiefe und Beitragstypen: [docs/project/linkedin-content-guide.md](../../../docs/project/linkedin-content-guide.md).
Ablage und Bildschema: [channels/README.md](../../../channels/README.md).
Titelbild: Skill `linkedin-titelbild`.

## Ablauf

1. Vorschau ohne Schreibzugriff: `npm run linkedin:post`
2. `npm run linkedin:prepare` ausführen — schreibt je Artikel `channels/linkedin/YYYY-MM-DD-slug.md`
   und setzt den Artikel auf `linkedinStatus: 'published'` mit `linkedinPostDate`
3. **Post-Text prüfen** gegen den Content Guide, Abschnitt „Detailtiefe und Knappheit“. Der
   Generator nimmt die ersten Absätze des Artikels; das ist ein Entwurf, kein fertiger Post
4. **Titelbild** mit dem Skill `linkedin-titelbild` erzeugen. Kein Post ohne Bild, kein Bild ohne
   Fußzeile mit Logo
5. Dem User die generierte Datei zeigen
6. Begleitbild im Finder anzeigen: `open -R <bildpfad>`
7. LinkedIn-Posting-Seite öffnen: `open "https://www.linkedin.com/feed/?shareActive=true"`

`linkedin:prepare` schreibt das Frontmatter sofort um. Nicht „zum Testen" ausführen.

## Formatierung

- **Hook:** max. 140 Zeichen, Frage oder Statement, kein Emoji, kein Hashtag
- **Hashtags:** 3–5, am Ende
- **Leerzeilen** zwischen Absätzen
- **Link im Post-Text**, als letzte Zeile vor den Hashtags (`👉 <url>`). Kein „Link im ersten
  Kommentar": ein geplanter Post nimmt keinen Kommentar mit, der Kommentar müsste nach der
  Veröffentlichung von Hand nachgeschoben werden (Entscheidung Andreas 2026-10-03 für
  siglochimmo, hier übernommen).
- **Quelle eines Konzepts** als kursive Fußnote vor den Hashtags: „*Hintergrund: … Autor, Werk, Jahr.*“

## LinkedIn-Artikel statt Post

Über 3.000 Zeichen wird es ein Artikel („Artikel schreiben“). Die Post-Datei enthält dann:

- Kopf: `**Beitragstyp:**`, `**Zielgruppe:**`, `**Status:**`, `**Cover:**` (1920×1080)
- Abschnitt „Einfügen in LinkedIn“ mit den Schritten Cover, Titel, Text aus der Markdown-Vorschau
- Abschnitte „Titel“, „Artikeltext“, „Begleittext beim Teilen“
- Abschnitt „Intern — nicht veröffentlichen“ für Zahlen und offene Fragen, die nicht in den Text gehören

Muster: `channels/linkedin/2026-12-01-verbindungspunkte-modell-code.md`.

## Neuen Artikel für LinkedIn vorbereiten

Im Frontmatter des Artikels:

```yaml
linkedinStatus: 'planned'
linkedinType: 'post'                  # oder 'article'
linkedinHook: 'Max 140 Zeichen Hook'  # optional, sonst aus description
hashtags:                             # optional, sonst aus series und tags
  - SystemsEngineering
```

## Nach dem Posten

**Post aus Blog-Artikel:** `linkedinStatus` und `linkedinPostDate` setzt das Script. Von Hand bleibt:

```yaml
linkedinUrl: 'https://www.linkedin.com/posts/...'
```

**Post ohne Artikel:** in der Post-Datei von Hand

1. `**Status:** veröffentlicht am TT.MM.JJJJ`
2. darunter `**LinkedIn:** <url>`
3. Weicht das Posting-Datum vom Dateinamen ab: Post-Datei und Asset-Ordner per `git mv` umbenennen,
   Pfade in `**Cover:**` und `recipe.json` anpassen. Danach findet grep den alten Namen nicht mehr.
4. Auf der Website eintragen: in `src/pages/publikationen.astro` ein Objekt in `externalPublications`
   mit `type: "linkedin"`, `title`, `url` (LinkedIn-Link), `pubDate` (Posting-Datum), `tags` und
   `excerpt` (Kurze Antwort, ein bis zwei Sätze). Die LinkedIn-Sektion zeigt es mit Datum sortiert.
5. Build, `npx playwright test tests/e2e/smoke.spec.ts -g Publikationen`, dann `npm run deploy`.
   Danach dem User `https://siglochconsulting.de/publikationen` zur Indexierung nennen.

## Posts ohne Artikel

Der Regelfall ist Artikel → Post. Entsteht ein Post direkt (Karussell, Statement-Grafik), wird
die Post-Datei von Hand unter `channels/linkedin/YYYY-MM-DD-slug.md` angelegt und führt
`**Eigene Seite:** /blog/<slug>` oder `**Eigene Seite:** keine — <Grund>`.
