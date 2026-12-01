---
name: linkedin-titelbild
description: "Titelbild oder Begleitbild für einen LinkedIn-Post oder LinkedIn-Artikel erzeugen: HTML schreiben, mit Playwright rendern, Fußzeile mit Logo, recipe.json. Verwenden bei: Titelbild, Cover, Begleitbild, Post-Bild, Branding, Logo ins Bild."
allowed-tools: Read, Grep, Glob, Write, Edit, Bash(npx playwright screenshot*), Bash(open*), Bash(git mv*)
---

# LinkedIn-Titelbild

Jedes Bild mit Text entsteht als HTML und wird mit Playwright gerendert. Kein Bild-LLM:
Im Testfall „Klarheit!“ (CR-021) ignorierte ChatGPT Farben, Logo und Fußzeile.

Ablage, Namensschema und `recipe.json`: [channels/README.md](../../../channels/README.md).

## Format und Muster

Muster kopieren, nicht neu erfinden. Jedes Muster hat eine `--src.html` im Ordner.

| Verwendung | Format | Datei | Muster in `channels/assets/` |
|---|---|---|---|
| Artikel-Cover („Artikel schreiben“) | 1920×1080 | `<motiv>--li-16x9.png` | `2026-12-01-verbindungspunkte/` (dunkel, Diagramm und Code) |
| Post, These, Vorher/Nachher | 1080×1350 | `<motiv>--li-4x5.png` | `2026-10-22-klarheit-ste/` (dunkel) |
| Post, Praxisfall | 1080×1350 | `<motiv>--li-4x5.png` | `2026-11-09-sicher-mit-ki/` (hell) |
| Szene, Pointe | 1080×1350 | `<motiv>--li-4x5.png` | Figur aus `_vorlagen/vorlage-figur-andreas-rossi--src.html`: `<defs>` kopieren, Pose per `<use>`, Beispiel `2026-10-23-agent-klippe/` |
| Mehrstufige Erklärung | 1080×1350 je Seite | `<motiv>--li-4x5-<n>.png`, `--li-doc.pdf` | `2026-10-11-fmea-karussell/` |

## Pflicht in jedem Bild

1. **Farben** aus dem Muster übernehmen:
   - dunkel: Hintergrund `#151515`, Akzent `#9BAA47`, Text `#FFFFFF` / `#CBD5E1`, Nebentext `#8A8A8A`
   - hell: Hintergrund `#F8F8F6`, Akzent `#68780E`, Text `#151515`, Nebentext `#6B6B6B`
2. **Schrift** Poppins 400/500/600 lokal aus `node_modules/@fontsource/poppins/` (DSGVO, kein CDN).
   Code in Menlo.
3. **Fußzeile:** Trennlinie, darunter Logo links und `siglochconsulting.de` rechts.
   - dunkel: `src/assets/logo/logo-dunkel.svg`
   - hell: `public/images/logo.svg`
4. **Rand:** Inhalt und Fußzeile auf derselben Kante, 150 px bei 1920 breit, 72 px bei 1080 breit.
5. **Inhalt:** ein Motiv aus dem Text. Jede Zahl im Bild steht auch im Text, mit demselben Wert.

Fußzeile im dunklen Artikel-Cover, als Vorlage:

```html
<style>
footer{position:absolute;left:150px;right:120px;top:900px;padding-top:36px;border-top:1px solid #3A3A3A;
       display:flex;justify-content:space-between;align-items:center}
footer img{height:52px}
footer span{font-size:22px;color:#CBD5E1}
</style>
<footer>
 <img src="../../../src/assets/logo/logo-dunkel.svg" alt="Sigloch Consulting">
 <span>siglochconsulting.de</span>
</footer>
```

## Ablauf

1. Ordner `channels/assets/<JJJJ-MM-TT>-<motiv-slug>/` anlegen, Datum wie in `channels/README.md`.
2. `<motiv>--src.html` schreiben. Pfade relativ zum Repo-Root mit `../../../`.
3. Rendern, Viewport gleich dem Format:
   ```bash
   npx playwright screenshot --viewport-size=1920,1080 --wait-for-timeout=1500 \
     "file://$PWD/channels/assets/<ordner>/<motiv>--src.html" channels/assets/<ordner>/<motiv>--li-16x9.png
   ```
4. PNG mit Read ansehen. Prüfen: Text abgeschnitten, Überlappung, Logo sichtbar, Fußzeile auf der Kante.
5. `recipe.json` schreiben. `reproduzieren` enthält den Befehl aus Schritt 3. `alt` beschreibt alles
   Sichtbare, auch die Fußzeile.
6. In der Post-Datei die Zeile `**Cover:**` mit Pfad setzen.
7. Bild und Text abgleichen: Zahlen, Namen und Begriffe gleich.
