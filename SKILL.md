---
name: agb-generator
description: Generiert rechtssichere AGB-Entwürfe für deutsche KMU, SaaS-Anbieter und Dienstleister nach aktuellem Rechtsstand (§§ 305–310 BGB, digitale Produkte §§ 327 ff., Kündigungsbutton § 312k, aktuelle BGH-Rechtsprechung). Prüft auch bestehende AGB auf unwirksame Klauseln und Abmahnrisiken. Use when drafting or reviewing German Terms & Conditions (AGB), when asked "erstelle mir AGB", "sind meine AGB rechtssicher", "prüfe diese AGB", or for B2B/B2C contract terms for SaaS, agencies, or service providers.
---

# AGB-Generator (Deutschland)

Erstellt AGB-Entwürfe und prüft bestehende AGB auf unwirksame Klauseln.
**Keine Rechtsberatung** — Entwürfe sind Arbeitsgrundlage für die anwaltliche
Prüfung, kein Ersatz dafür. Das dem Nutzer immer klar sagen.

## Wissensbasis

Lies IMMER zuerst `references/rechtsgrundlagen.md` — dort steht der recherchierte
Rechtsstand (Juli 2026) mit BGH-Rechtsprechung, Klauselverboten und
Musterformulierungen. Bei Nutzung deutlich nach Juli 2026: per WebSearch prüfen,
ob sich Rechtslage geändert hat (insb. angekündigte AGB-Reform, Basiszinssatz,
neue BGH-Urteile zu § 305 ff.).

## Modus A: AGB erstellen

### 1. Pflicht-Interview (nicht überspringen!)

Ohne diese Antworten keine brauchbaren AGB. Kompakt abfragen:

1. **Geschäftsmodell:** Was genau wird verkauft? (SaaS-Abo / einmalige Dienstleistung /
   Werkleistung wie Website-Erstellung / Retainer / physische Produkte)
2. **Zielgruppe:** Nur B2B, nur B2C, oder gemischt? → Bestimmt das gesamte Regelwerk
3. **Vertragsschluss:** Online (Checkout/Signup), per Angebot+Annahme, oder beides?
4. **Bei SaaS:** Laufzeiten? Automatische Verlängerung gewünscht? Kostenlose Testphase?
   Werden Kundendaten verarbeitet (→ AVV-Pflicht)?
5. **Bei Dienstleistern:** Werk- oder Dienstvertragscharakter? Entstehen urheberrechtlich
   geschützte Arbeitsergebnisse (Design, Code, Texte)?
6. **Zahlungsmodell:** Vorkasse, Rechnung, Abo-Abbuchung? Zahlungsziele?
7. **Firmendaten:** Rechtsform, Sitz (für B2B-Gerichtsstand)

Wenn der Nutzer Kontext-Dateien hat (CLAUDE.md, Firmenprofil), Firmendaten von
dort übernehmen statt fragen.

### 2. Struktur des Entwurfs

Standardgliederung (anpassen je nach Modell):

1. Geltungsbereich (mit Versionsdatum! — BGH III ZR 59/24)
2. Vertragsschluss
3. Leistungsbeschreibung / Leistungsumfang
4. Mitwirkungspflichten des Kunden (bei Dienstleistern)
5. Preise und Zahlungsbedingungen
6. Laufzeit und Kündigung (bei Dauerschuldverhältnissen — § 309 Nr. 9 beachten!)
7. Gewährleistung (B2C: nichts verkürzen; B2B: 1 Jahr möglich)
8. Haftung (BGH-konforme 3-Absatz-Struktur aus der Wissensbasis übernehmen)
9. Nutzungsrechte (bei kreativen Leistungen — „einräumen", nie „übertragen")
10. Datenschutz-Verweis (nur Verweis! Inhalte gehören in die Datenschutzerklärung)
11. Schlussbestimmungen (salvatorische Klausel NUR in der gesetzlichen Variante,
    Gerichtsstand nur B2B)

### 3. Regeln beim Schreiben

- **B2C und B2B im Zweifel trennen**: Bei gemischter Zielgruppe entweder zwei
  AGB-Dokumente oder klar gekennzeichnete B2B-Sonderklauseln („Gilt nur gegenüber
  Unternehmern i.S.d. § 14 BGB: …")
- Jede Klausel gegen die Top-10-Fehlerliste in der Wissensbasis prüfen
- Verzugszinsen als gesetzliche Formel, nie als fester Prozentsatz
- Bei B2C-Online-Abos: separaten Hinweis ausgeben, dass ein Kündigungsbutton
  (§ 312k BGB) auf der Website nötig ist — das können AGB nicht ersetzen
- Bei Fernabsatz B2C: Hinweis, dass Widerrufsbelehrung als eigenes Dokument
  nötig ist (+ Checkbox-Mechanik für digitale Leistungen erklären)
- Bei SaaS mit Kundendaten: AVV-Pflicht (Art. 28 DSGVO) als To-do ausgeben

### 4. Output

- Vollständiger AGB-Entwurf als Markdown (auf Wunsch als DOCX via docx-Skill)
- Danach eine Box **„Offene Punkte für den Anwalt"**: alle Stellen, wo eine
  Einzelfallentscheidung nötig ist oder Restrisiko besteht
- Abschlusshinweis: Entwurf vor Verwendung anwaltlich prüfen lassen; bei
  Abmahnung sofort Anwalt, nicht selbst antworten

## Modus B: Bestehende AGB prüfen

1. AGB einlesen (Text, Datei oder URL via WebFetch)
2. Jede Klausel klassifizieren: ✅ wirksam / ⚠️ riskant / ❌ unwirksam
   — Maßstab ist die Wissensbasis (Klauselverbote, BGH-Rechtsprechung, Top-10-Fehler)
3. Fehlende Pflichtklauseln identifizieren (z.B. keine Haftungsregelung = volle
   gesetzliche Haftung; kein Versionsdatum; keine Laufzeitregelung bei Abos)
4. Report ausgeben:
   - **Kritisch (abmahnfähig / nichtig):** Klausel zitieren, Grund + Fundstelle
     (§ / Urteil), konkreter Korrekturvorschlag
   - **Riskant:** dito
   - **Fehlend:** was ergänzt werden sollte und warum
   - Priorisierung: Was zuerst fixen?

## Grenzen (immer kommunizieren)

- Kein Ersatz für anwaltliche Prüfung — besonders bei: Plattform-/Marktplatzmodellen,
  internationalen Kunden, regulierten Branchen (Finanzen, Gesundheit, Versicherung)
- Widerrufsbelehrung, Datenschutzerklärung und AVV sind eigene Dokumente —
  dieser Skill erstellt AGB, weist aber auf die anderen Pflichtdokumente hin
- Rechtsstand der Wissensbasis: Juli 2026. Danach: aktuelle Lage verifizieren.
