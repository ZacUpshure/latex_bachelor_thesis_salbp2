# plan




## Theorie kapitel

### Übersicht

| Schlagwort | Karten | Inhalt |
|---|---|---|
| `01_Grundbegriffe` | 12 | Fließlinie, Taktzeit, Vorranggraph, Stationszeit, Leerzeit, Taktzeit gegenüber Durchlaufzeit |
| `02_SALBP` | 11 | Annahmen, die vier Varianten, Dualität, Bandwirkungsgrad, Glättungsindex |
| `03_Komplexitaet` | 6 | NP-Schwere, Relaxation, Bin Packing, Order Strength |
| `04_MIP_Modell` | 8 | Variablen, Zielfunktion, alle Restriktionen mit Begründung, LP-Relaxation |
| `05_Schranken` | 8 | LC1, LC2, früheste und späteste Station, relative Abweichung |
| `06_Heuristiken_RPW` | 14 | Positionswert, Konstruktionsschemata, Taktzeitsuche für SALBP-2 |
| `07_Simulated_Annealing` | 19 | Akzeptanzkriterium, Abkühlplan, Verschiebung und Tausch, Plateau-Problem, Einfluss der Startlösung |
| `08_Exakte_Verfahren` | 4 | Branch-and-Bound, Optimalitätslücke |
| `09_Transfer_Formulieren` | 7 | Formulierungsübungen, Notation, typische Fehler laut Leitfaden |


### RPW

Diese Seite (684) ist für dein Theorie-Kapitel weitgehend verzichtbar. RPW kommt hier gar nicht vor, es steht in Tabelle 8 auf S. 683. Die Seite zählt Verbesserungs- und Alternativverfahren auf, die du nicht brauchst.

**Durcharbeiten (zwei Stellen)**
- **5.1.3 "Search methods for SALBP-2 and SALBP-E"** ist der wichtigste Teil, auch wenn er nur drei Sätze lang ist. Die Aussage ist: SALBP-2 wird gelöst, indem man mehrfach SALBP-F-Instanzen mit verschiedenen Taktzeiten löst. Wenn man dabei ein heuristisches Verfahren wie RPW benutzt, ist das Gesamtverfahren eine Heuristik. Das ist die Brücke zwischen RPW (eigentlich für SALBP-1) und deinem SALBP-2-Problem. Lies dazu zusammen mit 5.1.3 den Abschnitt 4.2.1 (S. 679 ff.), der die Suche genauer erklärt.
- **Multi-pass heuristics** (erster Aufzählungspunkt oben) sind eine Randnotiz wert. Dort werden mehrere Prioritätsregeln oder stochastische Regeln wiederholt angewendet und die beste Lösung genommen. Das ist verwandt mit deiner Zufallsstartlösung, aber nicht dasselbe. Ein Satz zur Abgrenzung genügt.

**Nicht nötig**
- Flexible rule application, Reduction techniques und Combined solutions sind Spezialverbesserungen, die du nicht umsetzt.
- 5.1.2 mit Hoffmann-Heuristik, Gehrlein & Patterson, Fleszar & Hindi und Truncated enumeration sind Verfahren auf Basis exakter Enumeration. Auch die brauchst du nicht. Höchstens ein Halbsatz wie "daneben existieren Enumerationsheuristiken (z. B. Hoffmann, 1963)", damit man sieht, dass du die Landschaft kennst.
- 5.2 Genetic algorithms ist für dich irrelevant, da du Simulated Annealing nutzt. Dazu liest du den Abschnitt zu Simulated Annealing, falls Scholl & Becker einen haben, oder eine andere Quelle.

**Was für das Theorie-Kapitel zu RPW reicht**
1. Tabelle 8 (S. 683) für die Definition von pw_j.
2. Den Text vor Tabelle 8 zur Einordnung als Prioritätsregel (stationsorientiert gegen aufgabenorientiert).
3. Abschnitt 4.2.1 und 5.1.3 für die Anpassung an SALBP-2.
4. Tabelle 2 (S. 668) für die Notation.

Wenn dir etwas Bestimmtes unklar ist, schick mir die Seite oder den Absatz, bei dem du hängst, dann erkläre ich ihn dir Schritt für Schritt. Oft hilft ein kleines Zahlenbeispiel: Soll ich dir ein RPW-Beispiel mit 6 Aufgaben vorrechnen, damit das Verfahren greifbar wird?

### Exaktes Verfahren 

Ich lese zuerst deinen Plan, den Leitfaden und das State-of-the-art-Paper, damit der Abschnitt zu deiner Arbeit passt.

Ich habe Plan, Leitfaden, die Forschungslücke und vor allem Scholl & Becker (2006) durchgesehen. Der Abschnitt hat in deiner Arbeit eine klare Rolle: Er erklärt, **wie Optimalität erreicht wird und warum das MIP nur als Referenz dient**. Er sollte etwa 2–3 Seiten lang sein, weil das ganze Theoriekapitel nur 10–12 Seiten hat.

## Vorschlag für den Aufbau

| Teil | Inhalt | Fundstelle in Scholl & Becker (2006) |
|---|---|---|
| 1. Einordnung | Was „exakt“ heißt. SALBP-F ist NP-vollständig, SALBP-1 und -2 sind NP-schwer. Instanzen unterscheiden sich stark in der Schwierigkeit (Ordnungsstärke). | Abschn. 2, S. 668 |
| 2. Zurückführung auf SALBP-F | SALBP-2 wird durch wiederholtes Lösen von SALBP-F mit variierendem Takt c gelöst. Die Suche läuft im Intervall [LC, UC]. Die Strategien sind Lower-Bound-Suche und binäre Suche. | Abschn. 4.2.1, S. 681 |
| 3. Untere Schranken für SALBP-2 | LC1 = max{t_max, ⌈t_sum/m⌉}, LC2 (Bin-Packing-Argument), LC3 und LC4 nur kurz als destruktive Verbesserung. | Abschn. 4.1, S. 679–680 |
| 4. Branch-and-Bound | Konstruktionsschemata (stations- vs. aufgabenorientiert), Dominanzregeln (Maximallast, Jackson), Suchstrategien (Tiefensuche, LLBM). Dazu die direkten SALBP-2-Verfahren TBB-2 und SALOME-2. | Abschn. 3.2–3.4, S. 672–674; Abschn. 3.6, S. 675–679; Abschn. 4.2.2, S. 681–682 |
| 5. Dynamische Programmierung | Ein Absatz: Zustände sind Teilmengen von Aufgaben, das Problem entspricht einem kürzesten Weg, die Zahl der Zustände wächst exponentiell. | Abschn. 3.5, S. 674–675 |
| 6. MIP-Modelle und Grenzen | Standardsolver sind für reale Instanzen keine realistische Wahl. Branch-and-Cut-Ansätze können mit Enumerations-B&B nicht mithalten. | Abschn. 2, S. 668; Abschn. 3.6.3, S. 679 |
| 7. Überleitung | B&B braucht eine gute obere Schranke aus einer Heuristik. Das führt zum nächsten Abschnitt (Heuristiken). | Abschn. 5.3.2, S. 688 |

## Was du weglassen kannst

- Die SALBP-1-Schranken LM1–LM7.
- SALBP-E.
- Details der Speicherverwaltung für Dominanz (Nourie & Venta u. a.).
- Genetische Algorithmen. Sie gehören in den Heuristik-Abschnitt.
- Kirkpatrick (1983). Das Paper gehört zu Simulated Annealing, nicht hierher.

## Wichtige Hinweise

- **Das MIP-Modell steht nicht im Paper.** Scholl & Becker verzichten bewusst darauf (S. 668) und verweisen auf Scholl (1999, Kap. 2.2.1.2), Ugurdag et al. (1997) und weitere. Die Formulierung (Variablen, Nebenbedingungen) brauchst du aus einer dieser Quellen. Gehört sie schon in deinen Abschnitt „mathematisches Modell“, genügt hier ein Verweis.
- **Zweitzitate kennzeichnen.** SALOME-2 (Klein & Scholl 1996), Jackson (1956) und andere kennst du nur aus dem Survey. Zitiere sie dann als „zitiert nach Scholl & Becker (2006)“.
- **Zahlen aus eigenen Messungen.** Die Aussage, dass MIP für n = 50 an Grenzen stößt oder nicht, solltest du nicht aus dem Paper ableiten. Das Paper nennt die Grenzen nur qualitativ und für 2004. Die konkreten Werte gehören in die Ergebnisse (Leitfaden: beziffern statt behaupten).
- **Testfälle für die Implementierung.** Das Paper enthält zwei Beispiele mit bekannten Lösungen:
  - Abb. 1: n = 10, t_sum = 48, m = 6, optimaler Takt c* = 10, Lösung ({3,4},{1,5},{2,7},{6,8},{9},{10}).
  - Abb. 3: t_sum = 51, m = 5, LC1 = 11, LC2 = 10, LC3 = 12.

  Damit kannst du RPW, SA und MIP validieren. Übernimmst du die Graphen als Abbildung, brauchst du die Quellenangabe in der Unterschrift.
- **Wichtig für deine Forschungsfrage:** Scholl & Becker berichten, dass bei Tabu Search für SALBP-2 die Qualität der Startlösung für das Endergebnis „not very important“ sei (S. 688, nach Scholl 1999). Für SALBP-1 sei sie dagegen wichtig (S. 689). Das spricht gegen deine Erwartung eines RPW-Vorteils. Du solltest es im Heuristik-Abschnitt und bei der Herleitung der Forschungsfrage aufgreifen. Für SA ist es nicht belegt, deshalb ist deine Frage trotzdem berechtigt.

Soll ich auf dieser Basis einen ersten Textentwurf für den Abschnitt schreiben? Dann kläre ich vorher, ob das MIP-Modell schon in deinem Modell-Abschnitt steht.

Sources: Scholl & Becker (2006), European Journal of Operational Research 168, 666–693. Außerdem Leitfaden Prof. Voß, Plan_Bachelorarbeit und das Dokument zur Forschungslücke (alle aus dem Projekt).