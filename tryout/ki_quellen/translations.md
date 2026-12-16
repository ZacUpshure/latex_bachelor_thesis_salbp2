### Scholl & Becker (2006), 5.1.1
Diese Verfahren verwenden Prioritätswerte, die für die verschiedenen Aufgaben auf der Grundlage der Aufgabenlaufzeiten und der vorgegebenen Vorrangbeziehungen berechnet werden. Einige der effektivsten Verfahren sind in Tabelle 8 aufgeführt (vgl. Talbot et al., 1986; Hackman et al., 1989; Scholl und Voß, 1996). In jedem Fall werden die Aufgaben nach nicht-monoton steigenden Prioritätswerten sortiert, um eine Prioritätenliste zu erhalten. In Analogie zu den Verfahren zur exakten Lösung (vgl. Abschnitt 3.2) sind für Ansätze auf der Grundlage von Prioritätsregeln zwei Konstruktionsschemata relevant. Sie unterscheiden sich hinsichtlich der Art und Weise, wie die zuzuweisenden Aufgaben aus der Menge der verfügbaren Aufgaben ausgewählt werden (vgl. Talbot et al., 1986; Hackman et al., 1989; Scholl und Voß, 1996):

Stationsorientierte Verfahren. Sie beginnen mit der ersten Station (k = 1). Die folgenden Stationen werden nacheinander berücksichtigt. In jeder Iteration wird die Aufgabe mit der höchsten Priorität, die der aktuellen Station k zugewiesen werden kann, ausgewählt und zugewiesen. Wenn die Station k maximal ausgelastet ist, wird sie geschlossen und die nächste Station k + 1 geöffnet.

Für die Regel „MaxPW“ wird dieses Verfahren von Helgeson und Birnie (1961) als „Ranked Positional Weight Technique“ bezeichnet.• Aufgabenorientierte Verfahren. Aus allen verfügbaren Aufgaben wird diejenige mit der höchsten Priorität ausgewählt und der frühestmöglichen Station zugewiesen, der sie zugeordnet werden kann. Je nachdem, ob die Menge der verfügbaren Aufgaben unmittelbar nach der Zuweisung einer Aufgabe oder erst nach der Zuweisung aller derzeit verfügbaren Aufgaben aktualisiert wird, lassen sich aufgabenorientierte Methoden in „Immediate-Update-First“- und „General-First-Fit“-Methoden unterteilen (vgl. Wee und Magazine, 1982; Hackman et al., 1989).

Übersetzt mit DeepL.com (kostenlose Version)


### Scholl & Becker (2006), 4.2.1.
4.2.1. Iterative Suchverfahren: 
In Anlehnung an unsere Argumentation in Abschnitt 2 lässt sich SALBP-2 (Minimierung von c für ein gegebenes m) als das Problem formulieren, die kleinste Zykluszeit c zu finden, für die die entsprechende SALBP-F-Instanz (m, c) eine zulässige Lösung aufweist. Daher lässt sich SALBP-2 lösen, indem nacheinander SALBP-F-Instanzen mit m Stationen und verschiedenen Testzykluszeiten gelöst werden. Letztere sind auf ein Intervall [LC, UC] beschränkt, das durch eine untere und eine obere Grenze der Zykluszeit begrenzt ist. Während Untergrenzen anhand der in Abschnitt 4.1 beschriebenen Argumente berechnet werden können, lassen sich Obergrenzen aus einer beliebigen heuristischen Lösung für SALBP-2 ableiten.
(vgl. Abschnitt 5). Jedes exakte Verfahren für SALBP-1 (vgl. Abschnitt 3) lässt sich leicht für SALBP-F-Instanzen (m, c) anpassen, indem die gegebene Zykluszeit c berücksichtigt und alle Lösungen ausgeschlossen (ausgesondert) werden, die eine größere Anzahl von Stationen als m aufweisen. Dies wird erreicht, indem UM = m + 1 gesetzt wird. Die Effizienz der Lösung einer SALBP-2-Instanz hängt von der Reihenfolge ab, in der die Testzykluszeiten untersucht werden. Daher wurden verschiedene Suchverfahren vorgeschlagen und getestet, z. B. von Dar-El und Rubinovitch (1979), Hackman et al. (1989) sowie Klein und Scholl (1996). Zwei gängige Verfahren sind die folgenden:
- (lower bound search): Suche nach der unteren Grenze. Ausgehend von der unteren Grenze LC wird die Versuchszykluszeit c schrittweise um 1 erhöht, bis die jeweilige SALBP-F-Instanz (m, c) realisierbar ist.
- (binary search): Binäre Suche. Das Suchintervall [LC, UC] wird sukzessive in zwei Teilintervalle unterteilt, indem das Mittelelement c = b(LC + UC)/2c gewählt wird. Ist SALBP-F für c realisierbar, wird die Obergrenze UC auf die maximale Stationszeit in der entsprechenden Lösung gesetzt. Andernfalls wird LC gesetztbis c + 1. Die Suche endet mit der optimalen Zykluszeit UC, wenn UC = LC ist.

Zwei weitere Suchverfahren sind die Fibonacci-Binärsuche und die Obergrenzen-Suche. Rechnerische Experimente zeigen, dass die Binärsuche bei begrenzter Rechenzeit den besten Kompromiss darstellt (vgl. Scholl, 1999, S. 256). Werden die SALBP-F-Instanzen heuristisch gelöst, wird der gesamte Suchvorgang zu einer Heuristik (vgl. Abschnitt 5.1).

### Scholl & Becker (2006), 5.1.3.
5.1.3. Suchverfahren für SALBP-2 und SALBP-E
Wie bereits in den Abschnitten 4.2 und 4.3 erwähnt,
können Lösungen für SALBP-2 oder SALBP-E
durch iteratives Lösen von SALBP-F-Instanzen
mithilfe von SALBP-1-Verfahren gewonnen werden. Werden im Rahmen solcher Suchverfahren
heuristische Verfahren angewendet,
erhält man heuristische Lösungen für SALBP-2 oder
SALBP-E. Entsprechende Verfahren werden
unter anderem von Hackman et al. (1989), Scholl
und Voß (1996) sowie Ugurdag et al. (1997) beschrieben.


### Scholl & Becker (2006), 5.3.
5.3. Lokale Suche und Metastrategien Verfahren der lokalen Suche (oder Verbesserung) versuchen, eine gegebene realisierbare Lösung zu verbessern, indem sie diese iterativ in andere realisierbare Lösungen umwandeln. Solche Umwandlungen werden als „Züge“ bezeichnet. Lösungen, die sich aus einer gegebenen Lösung S mittels eines einzelnen Zuges ableiten lassen, werden als Nachbarlösungen oder Nachbarschaft von S bezeichnet. Traditionell versuchen Heuristiken der lokalen Suche, eine Abfolge von Zügen zu finden, die eine Folge sukzessive verbesserter Lösungen erzeugt und in einem lokalen Optimum endet, das möglicherweise weit von der Optimalität entfernt ist. Diese Schwierigkeit wird durch moderne Metastrategien wie die Tabu-Suche (TS; vgl. Glover und Laguna, 1997) und das simulierte Annealing (SA; vgl. Aarts und Korst, 1989) überwunden. Im Folgenden erörtern wir die Hauptkomponenten solcher Verfahren bei ihrer Anwendung auf SALBP-1 und SALBP-2.