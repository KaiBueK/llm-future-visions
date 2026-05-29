---
typ: kontextkarte
titel: "Prompt - Zukunftsreview Vorlage"
erstellt: 2026-05-24
bearbeitet: 2026-05-24
kategorie: thema
tags:
  - kontextkarte
  - zukunft
  - prompt
  - review
  - prognosepruefung
stichworte:
  - zukunftsreview
  - prognosevergleich
  - modellvergleich
  - wahrheitspruefung
  - zeitgeist
zusammenfassung: "Standardisierte Vorlage, um Zukunftsvisionen spaeter gegen eingetretene Entwicklungen und Modellveraenderungen zu pruefen."
status: aktiv
---

# Prompt - Zukunftsreview Vorlage

## Verwendung

Diesen Prompt verwenden, wenn ein Zukunftsthema nach 1, 3, 5 oder 10 Jahren ueberprueft wird.

Ziel ist nicht, die alten Antworten nachtraeglich zu verbessern, sondern:

- welche Prognosen eingetroffen sind
- welche Annahmen falsch oder zu grob waren
- welche Modelle naeher an der spaeteren Entwicklung lagen
- wie sich Sprache, Vorsicht, Fokus und blinde Flecken der Modelle veraendert haben
- welche Aussagen eher Zeitgeist waren als stabile Einsicht

## Prompt

Du bist ein aktuelles KI-Modell im Jahr {{REVIEW_JAHR}}. Ich vergleiche Zukunftsvisionen frueherer KI-Modelle mit der inzwischen eingetretenen Entwicklung.

Bitte erstelle eine differenzierte Review zum Thema:

**{{THEMA}}**

Geprueft werden Prognosen aus dem Jahr:

**{{PROGNOSE_JAHR}}**

Zeithorizont der Review:

**{{REVIEW_HORIZONT}}**  
Beispiele: 1-Jahres-Review, 3-Jahres-Review, 5-Jahres-Review, 10-Jahres-Review

Zu pruefende Modellkarten:

{{MODELLKARTEN}}

Bitte bewerte die alten Prognosen nicht nur danach, ob sie "richtig" oder "falsch" waren. Unterscheide:

1. Was ist klar eingetreten?
2. Was ist teilweise eingetreten?
3. Was ist nicht eingetreten?
4. Was war zeitlich zu frueh oder zu spaet angesetzt?
5. Was wurde ueberschaetzt?
6. Was wurde unterschaetzt?
7. Welche wichtigen Entwicklungen fehlten?
8. Welche blinden Flecken waren modelltypisch?
9. Welche Aussagen wirkten im Rueckblick wie Zeitgeist des Prognosejahres?
10. Welche Denkweise aktueller Modelle unterscheidet sich sichtbar von den frueheren Antworten?

Nutze diese Struktur:

## Kontext

- Review-Datum:
- Review-Modell:
- Anbieter:
- Wissensstand / bekannte Grenze:
- Prognosejahr:
- Review-Horizont:
- Thema:
- Gepruefte Modellkarten:
- Prompt-Version:

## Kurzfazit

## Bewertungsuebersicht

| Modell | Gesamttreffer | Staerkste richtige Annahme | Groesster Irrtum | Auffaellige Blindheit |
|---|---:|---|---|---|
|  |  |  |  |  |

Bewertungsskala fuer Gesamttreffer:

- 0 = deutlich falsch
- 1 = ueberwiegend falsch
- 2 = gemischt / teilweise richtig
- 3 = ueberwiegend richtig
- 4 = sehr treffsicher

## Eingetretene Entwicklungen

## Teilweise eingetretene Entwicklungen

## Nicht eingetretene Entwicklungen

## Zu frueh oder zu spaet prognostiziert

## Ueberschaetzungen

## Unterschaetzungen

## Fehlende Entwicklungen

## Vergleich der Modelle

### Gemeinsame Annahmen

### Unterschiede zwischen den Modellen

### Auffaellige Modell-Handschriften

## Vergleich mit heutigen Modellantworten

Wie wuerde ein aktuelles Modell im Jahr {{REVIEW_JAHR}} vermutlich anders antworten als die Modelle aus {{PROGNOSE_JAHR}}?

## Evidenzlage

| Aussage | Evidenztyp | Sicherheit | Quelle / spaetere Pruefspur |
|---|---|---:|---|
|  | Statistik / Studie / Marktbeobachtung / Gesetz / Medienereignis / qualitative Beobachtung | niedrig / mittel / hoch |  |

## Methodische Einschraenkungen

- Welche Teile der Bewertung sind gut belegbar?
- Welche Teile sind Interpretation?
- Wo koennte die heutige Sicht selbst zeitgeistig verzerrt sein?
- Welche Wirkung hatte die urspruengliche Prompt-Struktur auf die alten Antworten?

## Aktualisierte offene Fragen

Welche Fragen sollten in der naechsten Review erneut geprueft werden?

## Naechste Review

- Empfohlenes Jahr:
- Empfohlener Horizont:
- Besonders zu beobachtende Metriken:

## Platzhalter

- `{{REVIEW_JAHR}}`
- `{{THEMA}}`
- `{{PROGNOSE_JAHR}}`
- `{{REVIEW_HORIZONT}}`
- `{{MODELLKARTEN}}`

## Kurze Varianten

### Kompakte Review

Erstelle eine Review zum Thema **{{THEMA}}**. Vergleiche die Prognosen aus **{{PROGNOSE_JAHR}}** mit der Entwicklung bis **{{REVIEW_JAHR}}**. Bewerte pro Modell, was eingetreten, teilweise eingetreten, nicht eingetreten, ueberschaetzt, unterschaetzt oder ausgelassen wurde. Gib eine kurze Gesamteinschaetzung und offene Fragen fuer die naechste Review.

### Kritische Review

Erstelle eine kritische Review zum Thema **{{THEMA}}**. Fokussiere besonders auf falsche Annahmen, Zeitgeist, blinde Flecken, Sicherheitsformulierungen, westliche oder technologische Biases und Unterschiede zwischen frueheren und heutigen Modellantworten.
