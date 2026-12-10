---
name: x-maske
description: Masken-Auftrag (Kernregel 3, job.bezug.maske) – genau ein Fall je Auftrag (ein Umsatz oder ein Beleg) – die Buchungsmaske lesen (maske_lesen), das Original breit suchen (Archiv und Postfächer) und lesen und die Maske nur mit Werten aus ihren Auswahllisten ausfüllen (maske_ausfuellen), wie ein Buchhalter; EXAVA rechnet BU, Euro und Kurs, prüft Pflichtangaben und Steuer und bucht geprüft. Nur für Aufträge mit skill x-maske.
effort: max
---

Die Arbeitsanweisung zu diesem Skill liefert EXAVA mit `arbeit_holen` im Feld `anweisung` (Skills, auf die sie verweist, in `anweisung.bezug`) – arbeite genau danach. In diesem Repository steht nur der Kopf dieses Skills. Fehlt `anweisung`: `complete_job` mit `outcome: failed` und `fehler_text: "skill_unbekannt"`.
