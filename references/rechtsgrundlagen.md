# AGB-Recht Deutschland — Wissensbasis (Rechtsstand Juli 2026)

> Wissensgrundlage für den agb-generator Skill. Basiert auf Tiefenrecherche mit
> Primärquellen (gesetze-im-internet.de, BGH-Rechtsprechung, Kanzlei-Publikationen).
> Bei Anwendung nach 2026: aktuelle Rechtslage gegenprüfen (WebSearch), insbesondere
> die im Koalitionsvertrag 2025 angekündigte AGB-Reform.

## 1. Einbeziehung (§ 305 Abs. 2 BGB)

B2C — drei kumulative Voraussetzungen:
1. Ausdrücklicher Hinweis bei Vertragsschluss (nicht nachträglich)
2. Zumutbare Möglichkeit zur Kenntnisnahme
3. Einverständnis

**BGH III ZR 59/24 (10.07.2025):** Verweis auf online abrufbare AGB ohne
Versionsangabe ist unwirksam (Transparenzgebot § 307 Abs. 1 S. 2).
✅ Korrekt: „Es gelten unsere AGB in der Fassung vom [Datum], abrufbar unter [URL]."
❌ Unwirksam: „Es gelten unsere jeweils aktuellen AGB."

B2B: Hinweis + Möglichkeit zur Kenntnisnahme reicht; Internet-Verweis genügt
(BayObLG 102 AR 84/24 e, 14.08.2024).

## 2. Prüfungsreihenfolge Inhaltskontrolle

1. § 309 BGB (Verbote ohne Wertungsmöglichkeit) → immer nichtig
2. § 308 BGB (Verbote mit Wertungsmöglichkeit) → Einzelfall
3. § 307 BGB (Generalklausel: unangemessene Benachteiligung + Transparenzgebot)

**Keine geltungserhaltende Reduktion:** Unwirksame Klausel fällt komplett weg,
es gilt dispositives Gesetzesrecht (§ 306 BGB). Man kann nicht "zu viel fordern
und auf Kürzung hoffen".

## 3. B2B vs. B2C — Kernunterschiede

| Thema | B2C | B2B |
|---|---|---|
| §§ 308/309 | Direkt anwendbar | Nur als Leitbild über § 307 |
| Haftungsausschluss grobe Fahrlässigkeit | Absolut verboten (§ 309 Nr. 7b) | Formal möglich, praktisch von Gerichten meist verworfen → nicht empfehlen |
| Gewährleistungsverkürzung | Nicht möglich (2 Jahre zwingend) | Auf 1 Jahr möglich |
| Gerichtsstand | Nicht abdingbar (Wohnsitz Verbraucher) | Vereinbar wenn beide Kaufleute |
| Aufrechnungsverbot | Nur wenn Gegenforderung unbestritten/rechtskräftig | Weitergehend möglich, Totalverbot unwirksam |
| Rügefrist | Unwirksam (keine Rügepflicht!) | § 377 HGB gilt ohnehin |

Absolute Grenzen (auch B2B):
- Vorsatz nie ausschließbar (§ 276 Abs. 3 BGB)
- Leben/Körper/Gesundheit nie ausschließbar (§ 309 Nr. 7a, wirkt über § 307 auch B2B)
- ProdHaftG nie ausschließbar (§ 14 ProdHaftG)

## 4. SaaS-Spezifika

### Update-Pflicht (§§ 327 ff. BGB, nur B2C)
SaaS = digitale Dienstleistung. § 327f: Updates (inkl. Sicherheitsupdates) für
gesamte Vertragslaufzeit verpflichtend. Klauseln „Updates optional/ohne Gewähr"
sind B2C nichtig. B2B abweichend regelbar.

### Automatische Verlängerung (§ 309 Nr. 9 BGB, seit 01.03.2022, B2C)
- Erstlaufzeit: max. 2 Jahre
- Kündigungsfrist zum Ende der Erstlaufzeit: max. 1 Monat
- Stillschweigende Verlängerung: NUR auf unbestimmte Zeit, danach jederzeit
  kündbar mit max. 1 Monat Frist
❌ „verlängert sich um ein weiteres Jahr" = unwirksam (Neuverträge ab 03/2022)
✅ „verlängert sich auf unbestimmte Zeit; Kündigung dann mit Frist von einem
   Monat zum Monatsende möglich"

### Kündigungsbutton (§ 312k BGB, B2C-Online-Dauerschuldverhältnisse)
- Beschriftung: „Verträge hier kündigen" (oder gleichwertig eindeutig)
- Ständig, unmittelbar, leicht zugänglich; KEIN Login-Zwang davor
- Zweistufig: Button → Bestätigungsseite
- Fehlt er: Verbraucher kann jederzeit fristlos kündigen
- Gehört nicht in die AGB selbst, aber Hinweis an Nutzer ausgeben!

## 5. Dienstleister-Spezifika

### Werkvertrag vs. Dienstvertrag
| | Werkvertrag | Dienstvertrag |
|---|---|---|
| Geschuldet | Erfolg | Tätigkeit |
| Vergütung fällig | Nach Abnahme (§ 641) | Laufend |
| Mängelhaftung | 2 Jahre ab Abnahme | Keine Werkgewährleistung |
| Beispiele | Website-Erstellung, Logo, Gutachten | Beratung, Social-Media-Betreuung, Retainer |

Umdefinieren per AGB (Werk → Dienst zur Gewährleistungsvermeidung) hält § 307
nicht stand.

### Abnahmefiktion
✅ B2B: „Äußert sich der Auftraggeber nicht binnen 14 Tagen nach
Fertigstellungsanzeige, gilt das Werk als abgenommen." — B2C kritisch
(Überrumpelung), dort längere Frist + expliziter Hinweis in der Anzeige nötig.

### Mitwirkungspflichten
✅ „Kommt der Auftraggeber seinen Mitwirkungspflichten nicht fristgerecht nach,
verlängern sich vereinbarte Fristen entsprechend. Entstehende Mehrkosten trägt
der Auftraggeber."

### Nutzungsrechte (UrhG)
- Kein Work-for-hire in DE: „Übertragung aller Rechte" ist rechtlich unmöglich
- ✅ „räumt … das einfache/ausschließliche Nutzungsrecht ein"
- Kopplung an vollständige Zahlung zulässig und empfohlen
- Unbekannte Nutzungsarten: Schriftform (§ 31a UrhG)

## 6. Widerrufsrecht (Fernabsatz, B2C)

- Frist 14 Tage; bei fehlerhafter Belehrung: 12 Monate + 14 Tage (§ 356 Abs. 3)
- Digitale Inhalte (§ 356 Abs. 5): Erlöschen bei Beginn nur mit (1) ausdrücklicher
  Zustimmung + (2) Kenntnisbestätigung + (3) Bestätigung nach § 312f
- Digitale Dienstleistungen/SaaS (§ 356 Abs. 4): Erlöschen mit vollständiger
  Erbringung, wenn Zustimmung zum vorzeitigen Beginn + Bestätigung des Erlöschens
- Checkbox allein reicht nicht — vollständige Widerrufsbelehrung muss davor stehen
- Widerrufsbelehrung ist eigenes Dokument, gehört NICHT in die AGB integriert
  (aber als Anlage/separater Abschnitt üblich)

## 7. Haftungsklausel — BGH-konforme Standardstruktur

„Kardinalpflicht" MUSS in der Klausel selbst definiert werden, sonst
intransparent → unwirksam (BGH 2005).

```
(1) Der Anbieter haftet uneingeschränkt für Vorsatz und grobe Fahrlässigkeit
    sowie nach dem Produkthaftungsgesetz. Für fahrlässig verursachte Schäden
    aus der Verletzung des Lebens, des Körpers oder der Gesundheit haftet der
    Anbieter unbeschränkt.

(2) Für sonstige Schäden, die auf einfacher Fahrlässigkeit beruhen, haftet der
    Anbieter nur bei Verletzung einer wesentlichen Vertragspflicht
    (Kardinalpflicht). Kardinalpflichten sind solche Pflichten, deren Erfüllung
    die ordnungsgemäße Durchführung des Vertrags überhaupt erst ermöglicht und
    auf deren Einhaltung der Vertragspartner regelmäßig vertrauen darf. In
    diesen Fällen ist die Haftung auf den bei Vertragsschluss vorhersehbaren,
    vertragstypischen Schaden begrenzt.

(3) Im Übrigen ist die Haftung des Anbieters ausgeschlossen.
```

B2B optional: Absatz (2) + Haftungsobergrenze (z.B. Auftragswert/Jahresvergütung).
Grobe Fahrlässigkeit auch B2B NICHT ausschließen (Gerichte verwerfen es regelmäßig).

## 8. Zahlungsbedingungen

Verzugszinsen § 288 BGB (Basiszinssatz 1,27 % seit 01.07.2025, halbjährliche
Anpassung 1.1./1.7.):
- B2C: Basiszins + 5 pp
- B2B: Basiszins + 9 pp, zusätzlich 40 € Pauschale (§ 288 Abs. 5)

In AGB IMMER die gesetzliche Formel referenzieren („Zinsen in gesetzlicher
Höhe" / „5 bzw. 9 Prozentpunkte über dem Basiszinssatz"), nie feste Prozentsätze.

## 9. DSGVO-Trennung

| Dokument | Inhalt |
|---|---|
| AGB | Leistung, Preise, Haftung, Laufzeit |
| Datenschutzerklärung | Art. 13/14 DSGVO Informationspflichten |
| AVV (Art. 28) | Auftragsverarbeitung — bei SaaS mit Kundendaten PFLICHT |

Einwilligungen und DSGVO-Infos gehören NICHT in AGB (Transparenzgebot).
AVV als eigenständige Anlage möglich. Fehlender AVV: Bußgeld bis 2 % Weltumsatz.

## 10. Aktuelle Rechtsprechung (für Klausel-Checks)

- **BGH III ZR 59/24 (2025):** Dynamischer AGB-Verweis ohne Version unwirksam
- **BGH XI ZR 139/23 (2024):** Zustimmungsfiktion („gilt als genehmigt wenn kein
  Widerspruch binnen X Tagen") B2C unwirksam — betrifft Preiserhöhungs- und
  AGB-Änderungsklauseln
- **KG Berlin 23 U 15/22, 23 U 112/22 (2023):** Preisanpassung B2B muss reziprok
  sein (rauf UND runter), einseitige Erhöhungsklauseln = § 307-Verstoß

## 11. Top-10-Fehlerliste (NoGo-Check für jeden Entwurf)

1. Pauschaler Haftungsausschluss („Jede Haftung ausgeschlossen")
2. Gewährleistungsausschluss/-verkürzung B2C
3. Rügefrist für Verbraucher
4. Fehlender Kündigungsbutton-Hinweis bei B2C-Online-Abos
5. Verlängerung „um ein weiteres Jahr" statt unbestimmt (B2C)
6. Dynamischer AGB-Verweis ohne Versionsdatum
7. Ersetzende salvatorische Klausel („wird durch ähnliche Regelung ersetzt")
   — ✅ korrekt: „Anstelle der unwirksamen Bestimmung gilt die gesetzliche Regelung."
8. Gerichtsstandsklausel gegenüber Verbrauchern
9. „Übertragung aller Rechte" statt Nutzungsrechtseinräumung
10. Fehlender AVV-Hinweis bei datenverarbeitendem SaaS

## Quellen

- gesetze-im-internet.de: §§ 305–310, 312b/c/k, 327 ff., 288, 356 BGB; § 14 ProdHaftG; § 31a UrhG
- BGH III ZR 59/24; BGH XI ZR 139/23; KG Berlin 23 U 15/22 & 23 U 112/22; BayObLG 102 AR 84/24 e
- Bundesbank Basiszinssatz-Bekanntgabe 01.07.2025
- Kanzlei-Analysen: ADVANT Beiten, EY Law, Bird & Bird, Trusted Shops, Herfurth & Partner
