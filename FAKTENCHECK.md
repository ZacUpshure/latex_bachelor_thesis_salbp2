# Faktencheck-Liste (Branch `englisch-original`)

Stand: 20.12.2026

In diesem Branch steht wieder dein Originaltext. Claudes Übersetzungen und Korrekturen sind raus.
Jede Stelle, die Claude früher inhaltlich korrigiert hat, ist im PDF mit einem kleinen roten **[Fxx]** markiert.

Die Liste sagt nur, **was du prüfen sollst**. Die Lösung steht absichtlich nicht dabei.
Die früheren Korrekturen findest du bei Bedarf im Branch `main` (Commits stehen in der letzten Spalte).

Hilfreiche Quellen: Code-Repo (`SALBP-2_Bachelorarbeit`), Scholl & Becker 2006, Ritt & Costa 2018, Kirkpatrick 1983.

## Kapitel 1: Einleitung

| Nr. | Stelle (Zitat) | Was prüfen? | Commit |
|---|---|---|---|
| F1 | "As well as using a MIP Solver …" | Wird der MIP-Solver im Experiment benutzt? | d8caa58 |
| F2 | "given the same time budget" | Hat SA im Code ein Zeitbudget oder eine feste Zahl an Schritten? | d8caa58 |
| F3 | "at what instance size …" | Untersucht das Experiment verschiedene Instanzgrößen? | erledigt (Frageteil gestrichen) |
| F4 | "SALBP are integer linear programming problems." | Ist SALBP ein ILP oder lässt es sich als ILP formulieren? | d8caa58 |

## Kapitel 2: Theoretischer Hintergrund

| Nr. | Stelle (Zitat) | Was prüfen? | Commit |
|---|---|---|---|
| F5 | Beispiel Abb. 2.1: c = 10 s, Durchlaufzeit 30 s, E = 80 % | Was ist c laut Definition bei Stationszeiten 9, 9, 6? Rechnung danach neu prüfen | 56eb383 |
| F6 | "Untere Schranke: max( max t_j, [Σt_j / m])" | Welche Klammer ist gemeint: Runden oder Aufrunden? | 56eb383 |
| F7 | RPW-Beispiel "{A:4s, B:2s, C:3s, D:5s}, c = 7s" | Fehlen Angaben, die man zum Nachrechnen der Positionswerte braucht? | 56eb383 |
| F8 | Tabelle 2.3: MaxTL, MaxTS, MaxCPW | Stimmen die Beschreibungen mit Scholl & Becker 5.1.1 überein? | 56eb383 |
| F9 | "Nachbar von S genannt" | Passt der Buchstabe zur Lösung X davor? | 56eb383 |
| F10 | "an eine Nachbarstation zu verschieben" | Muss die Zielstation benachbart sein? | 56eb383 |
| F11 | "wenn beim Glühen ein Material erhitzt wird, kühlt es sehr langsam ab" | Was beschreibt Kirkpatrick genau: Ablauf von Erhitzen und Abkühlen | 56eb383 |
| F12 | Tabelle LP_j / ES_j | Sind Vorgänger und Nachfolger richtig zugeordnet? Wann ist ein Shift zulässig (Scholl & Becker 5.3.1)? | 56eb383 |
| F13 | "Optimierungsverfahren … NP-Hart sind" | Ist ein Verfahren NP-schwer oder ein Problem? | 56eb383 |
| F14 | "Als exakte Referenz dient das MIP-Modell." | Wird das MIP im Experiment benutzt? | 56eb383 |
| F15 | Nebenbedingung (2): Station_h ≥ Station_j und Formel darunter | Richtung des Zeichens und die Indizes i/j in der Formel prüfen (Ritt & Costa) | 56eb383 |
| F16 | Formel LC | Index t_J, Stellung der Summe, Art der Klammer prüfen (Ritt & Costa) | 56eb383 |

## Kapitel 3: Konzeption und Entwurf

| Nr. | Stelle (Zitat) | Was prüfen? | Commit |
|---|---|---|---|
| F17 | "configurations of what time budget …" | Was steht wirklich in `experiment.toml`? | 454e888, d8caa58 |
| F18 | "dreimal ausgeführt … MIP-Löser" | Wie viele Läufe pro Instanz gibt es wirklich? | 454e888 |
| F19 | Abb. 3.1 | Gibt es ein Solver-Interface im Code? Fehlt ein Solver? Was enthält die Konfiguration? | 454e888, 5d9fe65 |
| F20 | "The MIP solver is … a tool to see how well …" (auch Tabelle: solvers/ … MIP) | Wird der MIP-Solver benutzt? | d8caa58 |
| F21 | "further information like lower bounds" | Berechnet die Auswertung im Code eine untere Schranke? | d8caa58 |

## Kapitel 4: Implementierung

| Nr. | Stelle (Zitat) | Was prüfen? | Commit |
|---|---|---|---|
| F22 | "random seed, time budget and export location" | Was steht in `experiment.toml`? | e6ce0c3 |
| F23 | Grund für auskommentierten MIP-Code, "part of the appendix" | Stimmt der Grund? Steht der Code im Anhang? | e6ce0c3, 79940fb |
| F24 | "one for the station number, each station has exactly one task time" | Gehört die Zeit zu einer Station oder zu einer Aufgabe? | e6ce0c3 |
| F25 | "one station … many relations to other stations" | Station oder Aufgabe? | e6ce0c3 |
| F26 | "create a new list and then loop through the old list" | Welcher Datentyp wird erzeugt, welcher durchlaufen? | e6ce0c3 |
| F27 | "`pred[j].append[i]`" | Ist das gültiges Python? | e6ce0c3 |
| F28 | "the list is not yet sorted" | Ist das Ergebnis eine Liste oder ein Dictionary? | e6ce0c3 |
| F29 | "greedy logic to open the first task" | Wird eine Aufgabe geöffnet oder zugeordnet? | e6ce0c3 |
| F30 | "When the station load reaches (<= c), the station closes" | Wann genau wird im Code die nächste Station begonnen? | e6ce0c3 |
| F31 | Listing-Beschriftungen ab hier ("Auschnitt task assignment c Funktion") | Passen die Beschriftungen zum gezeigten Code? (betrifft fast alle folgenden Listings) | e6ce0c3, b73dfe2 |
| F32 | "(what function did he gave scaffold to ?)" | Deine offene Frage: in K16 nachsehen | b73dfe2 |
| F33 | "the predecessors of station 1 are station 2 and station 3" | Station oder Aufgabe? Passt das Beispiel zu lo? | b73dfe2 |
| F34 | "SA can also later shift and swap tasks into them" | Nutzt dein SA Swaps? | b73dfe2 |
| F35 | "could be improved as part of the appendix" | Anhang oder Ausblick? | b73dfe2 |
| F36 | "(could be appendix)" | Anhang oder Ausblick? | b73dfe2 |
| F37 | "If SA would be simultanously taking the other station loads into account, that would lead to … wander off aimlessly" | Was führt zu vielen gleich guten Schritten: nur die größte Station zu betrachten oder alle? | b73dfe2 |
| F38 | "the pipeline_controller component can iterate over the benchmark" | Wer läuft im Code über die Instanzen? | b73dfe2 |
| F39 | "calculates by how many percent the RPW based solutions was better, equal or worse" | Was wird gezählt, was in Prozent berechnet? | b73dfe2 |

## Kapitel 5: Ergebnisse

| Nr. | Stelle (Zitat) | Was prüfen? | Commit |
|---|---|---|---|
| F40 | "n=50 stations" (auch "That number of stations") | Steht n für Stationen oder Aufgaben? | 5d9fe65 |
| F41 | "optimized solution using SA … compared to the random solution" | Was wird genau mit was verglichen? | 5d9fe65 |
| F42 | "by how many percent is RPW better then, equal or worse" | Was wird gezählt, was in Prozent berechnet? | 5d9fe65 |
| F43 | "Scholl and Becker that the initial solution does not have a significant impact" | Für welches Verfahren gilt die Aussage bei Scholl & Becker? | 5d9fe65 |
| F44 | "it does not seem to be the case" | Widerspricht der Satz deinem eigenen Ergebnis davor? | 5d9fe65 |
| F45 | "answers the research question conclusively" | Ist die Frage nach der Instanzgröße beantwortet? | 5d9fe65 |
| F46 | "limit the flexability of how the results are reproducable" | Macht ein fester Seed die Läufe schlechter oder besser reproduzierbar? Was fehlt stattdessen? | 5d9fe65 |
| F47 | "weil random auch nicht auf das balancing achtet" | Ist das der einzige Grund? Was machen lo und hi im Code? | 2607c28 |
| F48 | Listing-Beschriftungen "Ausschnitt run log" über den JSON-Ausschnitten | Aus welcher Datei stammen die Ausschnitte? | 2607c28 |

## Nicht als Faktenfehler markiert, aber gut zu wissen

- **Kapitel 1 (Gliederung), Kap. 2, Abschnitt 3.2** und der neue Teil in **Kap. 5** sind in deinem Original auf Deutsch. Sie stehen hier unverändert.
- **Kapitel 5** endet mit deinem unvollständigen Satz ("Daraus zeigt sich auch …"). Der Rest war früher Claudes Übersetzung.
- **KI-Kennzeichnung ergänzt:** unter Abb. "Ablauf SA" (vollständig KI-generiert, K09) und unter dem `task_assignment_c`-Listing (KI-generiert, K06). Das ist keine Textänderung, sondern die ehrliche Markierung nach Weg A.
- **Unverändert übernommen** aus `main`: Titelseiten, Abstracts, Kap. 6, Anhang, Literaturverzeichnis, Makros.
- Rechtschreibung und Grammatik sind nicht markiert, nur inhaltliche Punkte.
- Die Kapitelüberschriften sind noch deutsch, und LaTeX ist noch auf Deutsch eingestellt (Silbentrennung, "Abbildung"). Das ändern wir erst, wenn deine Professorin Englisch erlaubt.
