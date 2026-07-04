# AGB-Generator — Claude Skill

Claude-Skill für rechtssichere AGB-Entwürfe (Deutschland). Für KMU, SaaS-Anbieter und Dienstleister.

## Was er kann

- **AGB erstellen**: Geführtes Interview (Geschäftsmodell, B2B/B2C, Vertragsschluss) → vollständiger AGB-Entwurf mit BGH-konformer Haftungsklausel
- **AGB prüfen**: Bestehende AGB gegen Klauselverbote (§§ 305–310 BGB) und aktuelle BGH-Rechtsprechung checken — mit Ampel-Bewertung und Korrekturvorschlägen

## Wissensbasis (Rechtsstand Juli 2026)

Der Skill enthält eine recherchierte Wissensbasis mit:
- Klauselverboten §§ 308/309 BGB, B2B/B2C-Unterschieden
- SaaS-Spezifika: Update-Pflicht (§§ 327 ff.), Kündigungsbutton (§ 312k), Laufzeitregeln (§ 309 Nr. 9)
- Aktueller BGH-Rechtsprechung (u.a. III ZR 59/24: dynamische AGB-Verweise unwirksam)
- Top-10-Fehlerliste aus der Abmahnpraxis

## Installation

```bash
git clone https://github.com/altovate-GmbH/agb-generator-skill.git
cp -r agb-generator-skill ~/.claude/skills/agb-generator
```

Dann in Claude Code einfach: *"Erstelle mir AGB für mein SaaS"* oder *"Prüfe diese AGB"*.

## Wichtig

**Keine Rechtsberatung.** Die Entwürfe sind Arbeitsgrundlage für die anwaltliche Prüfung — kein Ersatz dafür. Bei Plattformmodellen, internationalen Kunden oder regulierten Branchen immer Anwalt einschalten.

## License

MIT — Built by [Alexander Buchmann](https://altovate.de) / Altovate GmbH
