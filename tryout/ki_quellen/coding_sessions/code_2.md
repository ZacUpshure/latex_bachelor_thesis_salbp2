# code 2
## Info
model: claude opus 5.5 Mittel
## Inhalt

promt:
> ich habe diese anweisung bekommen, mir gehts aber nicht so gut, ich kann das gerade nicht so gut verstehen wegen meinen adhs:

Alle drei Tests sind richtig: 8, 8 und 1058. Damit steht `objective`, und du kannst dich darauf verlassen, wenn SA später Tausende Lösungen bewertet. Falls du die Tests als `assert` schreibst, hast du sie dauerhaft als Sicherung.

**Als Nächstes: der Shift.** Nimm wieder dein Beispiel: Task `j` liegt in Station 3. Seine Vorgänger liegen in den Stationen 1 und 2, seine Nachfolger in 5 und 7.

1. In welche Stationen darf `j` verschoben werden, ohne einen Vorrang zu verletzen? Gib den **Bereich** an und begründe jede der beiden Grenzen.
2. Wie kommst du aus `{task: station}` sowie `pred` und `succ` auf die untere und obere Grenze? Wo erscheint `m`, und was passiert, wenn ein Task gar keine Vorgänger oder gar keine Nachfolger hat?
3. Du kannst zuerst irgendeine Station wählen und danach auf Zulässigkeit prüfen, oder zuerst den zulässigen Bereich bestimmen und dann daraus wählen. Welcher Weg verschwendet weniger Versuche, und was kostet jeder?
4. Was gibst du zurück, wenn in diesem Bereich nur die **aktuelle** Station liegt?

Beschreib mir deine Antworten zu 1 bis 4 in Worten oder Pseudocode, noch ohne Python.

Die Warnung wegen der leeren Listen hat sich offenbar erledigt. Falls nicht, schick mir die Meldung.

antwort: `rk8xhLMC`
```markdown
Das ist okay, wir nehmen es Stück für Stück.

**Kurz gesagt:** Deine Tests haben geklappt. Jetzt geht es um eine neue Sache: Du willst **einen Task in eine andere Station verschieben** („Shift“). Dafür sollst du dir erst überlegen, **wohin er überhaupt darf**. Du sollst noch keinen Code schreiben, nur in Worten antworten.

**Das Beispiel:**
- Task `j` steht gerade in **Station 3**
- Seine Vorgänger (müssen *vor* ihm kommen) stehen in **Station 1 und 2**
- Seine Nachfolger (müssen *nach* ihm kommen) stehen in **Station 5 und 7**

Die Regel lautet: `j` darf nicht vor einem Vorgänger landen und nicht hinter einem Nachfolger.

**Die 4 Fragen in einfach:**

1. **Von welcher bis zu welcher Station darf `j` stehen?**
   Tipp: Schau, welcher Vorgänger am *weitesten hinten* steht und welcher Nachfolger am *weitesten vorne*.

2. **Wie rechnest du das allgemein aus?**
   Also nicht nur für dieses Beispiel, sondern für jeden Task. Dazu noch zwei Sonderfälle: Was gilt, wenn ein Task **keine Vorgänger** hat, und was, wenn er **keine Nachfolger** hat? (`m` ist die Anzahl der Stationen. Überleg, wo die als Grenze gebraucht wird.)

3. **Welcher Weg ist schlauer?**
   - A: Zufällig eine Station wählen und dann prüfen, ob sie erlaubt ist
   - B: Erst ausrechnen, welche Stationen erlaubt sind, und dann eine davon wählen

   Welcher Weg braucht weniger Fehlversuche?

4. **Was tust du, wenn nur die aktuelle Station erlaubt ist?**
   Dann kann `j` sich ja nicht bewegen. Was soll die Funktion dann zurückgeben?

**Der letzte Satz** heißt nur: Die Warnung von vorher ist wahrscheinlich weg. Wenn nicht, schick sie mit.

Fang ruhig nur mit **Frage 1** an. Schreib mir deine Antwort, auch wenn du dir unsicher bist, und ich sag dir, ob sie stimmt. Mehr musst du gerade nicht machen.
```
---

promt:
> also j darf zwischen 3 und 4 stehen oder


antwort: `D3L2aJqy`
```markdown
Fast. 3 und 4 sind richtig, aber **2 und 5 sind auch erlaubt**.

Warum? `j` darf in **derselben Station** stehen wie ein Vorgänger oder Nachfolger. Er darf nur nicht *davor* bzw. *dahinter* landen.

- **Untere Grenze:** Der hinterste Vorgänger steht in Station 2. `j` darf also nicht vor 2 stehen, aber in 2 ist okay.
- **Obere Grenze:** Der vorderste Nachfolger steht in Station 5. `j` darf also nicht hinter 5 stehen, aber in 5 ist okay.

**Bereich: Station 2 bis 5.**

Als Regel heißt das:
- untere Grenze = **größte** Station der Vorgänger
- obere Grenze = **kleinste** Station der Nachfolger

Damit hast du Frage 1 fertig. Wenn du magst, schau dir als Nächstes Frage 2 an: Was passiert, wenn `j` **gar keine** Vorgänger hat? Wo wäre dann die untere Grenze?
```
---

promt:
> dann ist die untere grenze 0 ?


antwort: `972zho7U`
```markdown
Fast. Die Idee stimmt: Ohne Vorgänger darf `j` ganz nach vorne, also in die **erste Station**.

Ob das 0 oder 1 ist, hängt davon ab, wie deine Stationen nummeriert sind. In deinem Beispiel heißen sie 1, 2, 3, 5, 7. Sie fangen also bei **1** an, und die untere Grenze ist dann **1**.

(Würdest du in deinem Code bei 0 anfangen zu zählen, wäre es 0. Wichtig ist nur, dass es die erste Station ist, die es gibt.)

Jetzt die andere Seite: Was ist die **obere Grenze**, wenn `j` **keine Nachfolger** hat? Tipp: Dafür brauchst du `m`, also die Anzahl der Stationen.
```
---

promt:
> die obere grenze wäre dann die letzte station ?


antwort: `hPP4bhL6`
```markdown
Ja, genau. Wenn die Stationen bei 1 anfangen, ist die letzte Station **`m`**. (Wenn du bei 0 anfängst, wäre es `m - 1`.)

Damit hast du Frage 2 fertig. Zusammen sieht das so aus:

```
untere = größte Station der Vorgänger   (keine Vorgänger → 1)
obere  = kleinste Station der Nachfolger (keine Nachfolger → m)
erlaubt: alle Stationen von untere bis obere
```

Als Nächstes kommt **Frage 3**, die ist eher kurz:
- **Weg A:** Du wählst irgendeine Station und prüfst dann, ob sie erlaubt ist.
- **Weg B:** Du rechnest erst `untere` und `obere` aus und wählst dann eine Station zwischen diesen beiden.

Welcher Weg führt seltener zu einem Fehlversuch?
```
---

promt:
> Weg B oder ?


antwort: `NckA2cg9`
```markdown
Ja, richtig: **Weg B**.

Was die Wege kosten:
- **Weg A:** Ein einzelner Versuch geht schnell, aber viele Versuche landen auf einer verbotenen Station. Bei vielen Stationen und einem kleinen erlaubten Bereich triffst du fast immer daneben. Außerdem musst du bei jedem Versuch neu die Vorgänger und Nachfolger prüfen.
- **Weg B:** Du gehst **einmal** die Vorgänger und Nachfolger durch und hast dann `untere` und `obere`. Danach ist **jede** Station, die du wählst, sicher erlaubt. Du hast also keine Fehlversuche.

Jetzt fehlt nur noch **Frage 4**: Stell dir vor, `untere` und `obere` sind beide 3, und `j` steht schon in 3. Dann kann er nirgendwohin. Was soll deine Funktion in diesem Fall zurückgeben?
```
---

promt:
> dann gibt er einfach j zurück ?


antwort: `8eoaAnZt`
```markdown
Fast. Die Idee stimmt: Es passiert keine Bewegung. Aber `j` zurückzugeben ist etwas ungenau, denn `j` ist der Task und nicht die Station. Und wenn du einfach die alte Station zurückgibst, sieht das für SA wie ein normaler Zug aus, der aber nichts ändert. SA würde dann eine „neue“ Lösung bewerten, die gar nicht neu ist, und das kostet Zeit.

Besser ist es, ein Zeichen für **„kein Zug möglich“** zurückzugeben, zum Beispiel **`None`**. Dann weiß SA: Ich nehme einen anderen Task oder einen anderen Zug.

Damit hast du alle 4 Fragen beantwortet. So kannst du es zurückschicken:

```
1. j darf in Station 2 bis 5.
   Untere Grenze = größte Vorgänger-Station (2),
   obere Grenze = kleinste Nachfolger-Station (5).
   Gleiche Station wie Vorgänger/Nachfolger ist erlaubt.

2. untere = max(station[p] für p in pred[j]), ohne Vorgänger → 1
   obere  = min(station[s] für s in succ[j]), ohne Nachfolger → m

3. Weg B: erst den Bereich berechnen, dann wählen.
   Kostet einmal Vorgänger und Nachfolger durchgehen, danach keine Fehlversuche.
   Weg A: jeder Versuch ist billig, aber viele Versuche sind verschwendet.

4. Wenn nur die aktuelle Station erlaubt ist: None zurückgeben (kein Zug möglich).
```

Das hast du gut gemacht, obwohl es dir heute nicht gut geht. Mach ruhig erst mal eine Pause, bevor du weitermachst.
```
---

promt:
> so geht es weiter, kannst du mich dort schrittweise durchführen ? :

Was du noch festlegen musst

1. Nummerierung: Du schreibst "keine Vorgänger → Station 1" und "keine Nachfolger → Station `m`". Deine `list_to_dict` zählt aber ab 0. Was sind bei dir dann die Standardwerte für `lo` und `hi`? Was passiert sonst, wenn du die beiden Zählweisen mischst?
2. Leere Mengen in Python: `max([])` und `min([])` werfen einen Fehler. Wie behandelst du einen Task ohne Vorgänger oder ohne Nachfolger, ohne dafür zwei `if` zu schreiben? Es gibt ein Argument von `max` und `min`, das genau dafür gedacht ist.
3. Der Bereich enthält die aktuelle Station. Wenn du jetzt eine andere auswählen willst: Wie ziehst du die aktuelle aus dem Bereich heraus? Und warum ist `lo == hi` der einzige Fall, in dem das nicht klappt?
4. Was die Schleife mit `None` macht: Dein `generate_neighbor` gibt dann `None` zurück. Zählt das als Iteration von SA, oder wählst du einen anderen Task, bis ein Shift möglich ist? Beides ist vertretbar, aber es verändert, wie viele echte Züge pro Temperaturstufe passieren. Entscheide und halte es fest, denn das gehört in die Beschreibung des Verfahrens.

Aufgabe: Schreib eine kleine Funktion, die für einen Task `lo` und `hi` zurückgibt. Sie braucht die Lösung, `pred`, `succ` und `m`. Mehr noch nicht: kein Zufall, kein Verschieben.
Test mit deiner Tabelle. Bau ein Mini-Beispiel nach: Task `j` mit Vorgängern in den Stationen 1 und 2 und Nachfolgern in 5 und 7, bei `m = 7`. Welches Ergebnis erwartest du in deiner Nummerierung? Dann ein zweiter Test für einen Task ohne Vorgänger und einen für einen Task ohne Nachfolger.
Zeig mir die Funktion und die drei Ergebnisse.


antwort: `X73iizYM`
```markdown
Ja, gern. Wir machen es wie vorhin: immer eine Sache, und du antwortest kurz.

**Worum es insgesamt geht:** Am Ende schreibst du eine kleine Funktion, die für einen Task `lo` (untere Grenze) und `hi` (obere Grenze) ausrechnet. Die Punkte 1 bis 4 sind Dinge, die du vorher klären sollst.

**Schritt 1: Die Nummerierung**

Vorhin haben wir gesagt, die Stationen fangen bei **1** an und gehen bis **`m`**. Deine Funktion `list_to_dict` fängt aber bei **0** an zu zählen.

Ein Beispiel mit `m = 7`, also 7 Stationen:
- Zählweise ab 1: `1, 2, 3, 4, 5, 6, 7`
- Zählweise ab 0: `0, 1, 2, 3, 4, 5, 6`

**Frage an dich:** Bei der Zählweise ab 0, welche Nummer hat dann die **erste** Station und welche die **letzte**? Das sind deine Standardwerte für `lo` und `hi`.
```

---

promt:
> erste station wie du meintest ist m-1 und letzte station ist m oder ?

antwort: `Zgi2QFYi`
```markdown
Nicht ganz, aber das ist leicht zu verwechseln. Schau nochmal auf die Liste mit `m = 7`:

`0, 1, 2, 3, 4, 5, 6`

- Die **erste** Station ist **0**
- Die **letzte** Station ist **6**, und 6 ist `7 - 1`, also **`m - 1`**

Damit gilt:
- **`lo` ohne Vorgänger = 0**
- **`hi` ohne Nachfolger = `m - 1`**

**Warum Mischen gefährlich ist:** Würdest du `hi = m` nehmen, also 7, könnte ein Task in Station 7 landen. Die gibt es bei dir aber gar nicht, denn du hast nur 0 bis 6. Dann hättest du plötzlich eine Station zu viel, und dein Ergebnis wäre falsch.

**Schritt 2: Leere Listen**

In Python geht das nicht:
`python
max([])   # Fehler!
`
Wenn ein Task keine Vorgänger hat, ist die Liste leer, und `max` stürzt ab.

Dafür gibt es bei `max` und `min` ein Extra-Argument namens **`default`**. Das ist der Wert, der zurückkommt, wenn die Liste leer ist. Zum Beispiel:
`python
max([], default=5)   # ergibt 5
max([2, 4], default=5)   # ergibt 4
`

**Frage an dich:** Was schreibst du bei `lo` als `default`, und was bei `hi`? (Tipp: Das sind genau die zwei Werte, die wir gerade festgelegt haben.)
```

---

promt:
> achso also sind dann die default values für lo, default=0 und hi, default=m-1

antwort: `H6jCYyj8`
```markdown
Ja, genau richtig! 🎉

Im Code sieht das so aus:
`python
lo = max((station[p] for p in pred[j]), default=0)
hi = min((station[s] for s in succ[j]), default=m - 1)
`
Damit brauchst du keine zwei `if` mehr. Das ist Punkt 2.

**Schritt 3: Die aktuelle Station herausnehmen**

Der erlaubte Bereich geht von `lo` bis `hi`. Darin liegt aber auch die Station, in der `j` **gerade schon steht**. Wenn du die wählst, bewegt sich nichts. Du willst also nur die **anderen** Stationen.

Ein Beispiel: `lo = 1`, `hi = 4`, und `j` steht gerade in Station 2.
- Der Bereich ist: `1, 2, 3, 4`
- Ohne die aktuelle Station bleibt: `1, 3, 4`

**Frage an dich:** Jetzt nimm `lo = 3`, `hi = 3`, und `j` steht in 3. Was bleibt übrig, wenn du die aktuelle Station herausnimmst?
```

---

promt:
> none

antwort: `9E9qqgtQ`
```markdown
Genau, es bleibt **nichts** übrig, also eine leere Liste. Und dann gibt deine Funktion `None` zurück. Richtig!

**Warum passiert das nur bei `lo == hi`?**
Die aktuelle Station liegt immer im Bereich, weil die Lösung ja zulässig ist. Wenn du eine Station herausnimmst, bleibt nur dann nichts übrig, wenn der Bereich genau **eine** Station hat. Und das ist nur der Fall, wenn `lo` und `hi` gleich sind.

Im Code geht das so:
`python
moeglich = [s for s in range(lo, hi + 1) if s != station[j]]
`
Achtung: `hi + 1`, weil `range` die obere Zahl nicht mitzählt. Das war Punkt 3.

**Schritt 4: Was passiert bei `None`?**

Hier gibt es kein Richtig oder Falsch, du musst dich nur **entscheiden**:

- **Option A:** `None` zählt als normaler Durchlauf von SA. Es passiert dann einfach nichts, und SA geht zum nächsten Schritt.
  → einfach, aber manche Durchläufe sind „leer“
- **Option B:** Bei `None` wählst du sofort einen anderen Task, bis ein Shift klappt.
  → jeder Durchlauf ist ein echter Zug, aber du brauchst eine kleine Schleife

**Frage an dich:** Welche Option nimmst du? Wenn du unsicher bist: B ist meistens die übliche Wahl, weil dann jede Temperaturstufe gleich viele echte Züge hat.
```
---

promt:
> gut dann nehme ich B

antwort: `5LNyXAai`
```markdown
Gut, B ist eine gute Wahl. Schreib dir dazu einen Satz auf, zum Beispiel: *„Wenn ein Task nicht verschoben werden kann, wird ein anderer Task gewählt.“* Das gehört später in die Beschreibung deines Verfahrens.

Ein kleiner Hinweis für später: Bau eine **Obergrenze** für die Versuche ein, zum Beispiel 100. Sonst läuft die Schleife ewig, falls wirklich kein Task beweglich ist. Das ist selten, aber möglich.

Damit hast du **alle 4 Punkte geklärt**. Jetzt kommt die eigentliche Aufgabe.

**Schritt 5: Die Funktion**

Du hast die zwei wichtigen Zeilen eigentlich schon. Du musst sie nur in eine Funktion packen. So kann das Gerüst aussehen:

`python
def bounds(j, station, pred, succ, m):
    lo = ...
    hi = ...
    return lo, hi
`

`station` ist dein Dictionary `{task: station}`.

**Aufgabe an dich:** Füll die zwei `...` aus. Du kannst die Zeilen von vorhin nehmen, wenn du sie nicht mehr im Kopf hast: Sie stehen zwei Nachrichten weiter oben. Schick mir dann deine Funktion, und danach machen wir die Tests.
```
---

promt:
> def bounds(j: int, 
           station: dict[int, int], 
           pred: defaultdict[int, list[int]], 
           succ: defaultdict[int, list[int]], 
           m: int):
    lo: int = max((station[p] for p in pred[j]), default=0)
    hi: int = min((station[s] for s in succ[j]), default=m - 1)
    return lo, hi


antwort: `dJEcqu82`
```markdown
Die Funktion ist richtig. 👍

Zwei Kleinigkeiten, beide nicht schlimm:
- Ganz oben in der Datei brauchst du `from collections import defaultdict`, falls es da noch nicht steht.
- Wenn du magst, kannst du noch angeben, was die Funktion zurückgibt: `-> tuple[int, int]` hinter die Klammer, vor den Doppelpunkt.

**Schritt 6: Der erste Test**

Das Beispiel war in der Zählweise **ab 1**:
- Vorgänger in Station **1** und **2**
- Nachfolger in Station **5** und **7**
- `m = 7`

Deine Funktion zählt aber **ab 0**. Also musst du jede Station um 1 verkleinern.

**Frage an dich:** Wie heißen die vier Stationen in der Zählweise ab 0? Und welche Werte erwartest du dann für `lo` und `hi`?
```
---

promt:
> station 0 bis 6 bei m=7, lo=0 und hi=m-1


antwort: `mT37gNvg`
```markdown
Das ist der Fall **ohne** Vorgänger und Nachfolger, den brauchen wir gleich auch noch. 🙂 Hier geht es aber um die **vier konkreten Stationen** aus dem Beispiel.

Wir rechnen jede einfach minus 1:
- Vorgänger: 1 → **0**, 2 → **1**
- Nachfolger: 5 → **4**, 7 → **6**

Und dann:
- `lo` = größte Vorgänger-Station = max(0, 1) = **1**
- `hi` = kleinste Nachfolger-Station = min(4, 6) = **4**

Erwartet wird also **`(1, 4)`**. Das ist derselbe Bereich wie vorhin (2 bis 5), nur ab 0 gezählt.

Als Test im Code, mit erfundenen Task-Nummern:
`python
# Tasks: 1, 2 = Vorgänger, 3 = j, 4, 5 = Nachfolger
station = {1: 0, 2: 1, 3: 2, 4: 4, 5: 6}
pred = defaultdict(list, {3: [1, 2]})
succ = defaultdict(list, {3: [4, 5]})

assert bounds(3, station, pred, succ, m=7) == (1, 4)
`

**Schritt 7: Die zwei anderen Tests**

Jetzt kommt das, was du gerade gesagt hast. Nimm dieselben Daten, aber:
- **Test 2:** Task **1**. Der hat keine Vorgänger. Was erwartest du für `lo`?
- **Test 3:** Task **5**. Der hat keine Nachfolger. Was erwartest du für `hi`?

Tipp: Für die *andere* Grenze schau, ob Task 1 Nachfolger hat bzw. Task 5 Vorgänger. In diesem Mini-Beispiel haben sie keine, also greift auch dort der Default.
```
---

promt:
> b = bounds(1, station, pred, succ, m=7)
führt zu (0, 6) in der ausgabe
b = bounds(5, station, pred, succ, m=7)
genau so (0, 6)


antwort: `EaAeNYJ7`
```markdown
Beide Ergebnisse sind richtig, deine Funktion funktioniert. ✅

Mir ist dabei aber etwas am **Testbeispiel** aufgefallen, das war mein Fehler: In meinen Daten kennt nur Task 3 seine Nachbarn. Wenn aber Task 1 ein Vorgänger von 3 ist, dann ist 3 auch ein **Nachfolger von 1**. Das fehlte in `succ`. Deshalb kam beide Male `(0, 6)` heraus, weil beide Grenzen auf den Default gefallen sind.

So sind die Daten vollständig:
`python
station = {1: 0, 2: 1, 3: 2, 4: 4, 5: 6}
pred = defaultdict(list, {3: [1, 2], 4: [3], 5: [3]})
succ = defaultdict(list, {1: [3], 2: [3], 3: [4, 5]})
`

Jetzt testen die Fälle wirklich, was sie sollen:
- **Task 1:** keine Vorgänger → `lo = 0`. Nachfolger ist 3 in Station 2 → `hi = 2`. Erwartet: **`(0, 2)`**
- **Task 5:** Vorgänger ist 3 in Station 2 → `lo = 2`. Keine Nachfolger → `hi = 6`. Erwartet: **`(2, 6)`**

Als Tests:
`python
assert bounds(3, station, pred, succ, m=7) == (1, 4)
assert bounds(1, station, pred, succ, m=7) == (0, 2)
assert bounds(5, station, pred, succ, m=7) == (2, 6)
`

Lass die drei Zeilen bitte einmal laufen. Wenn nichts passiert, also keine Fehlermeldung kommt, sind alle drei Tests bestanden. Danach hast du alles, was die Aufgabe verlangt: die Funktion und die drei Ergebnisse. Das kannst du dann so zurückschicken.
```
---

promt:
> (2, 6) für j=5 und (0, 2) für j=1


antwort: `qNDtgZ5u`
```markdown
Beide richtig, damit sind alle drei Tests bestanden. 🎉

Hier ist alles zusammen, das kannst du so zurückschicken:

`
Festlegungen:
1. Nummerierung ab 0: lo-Default = 0, hi-Default = m - 1.
   Beim Mischen könnte ein Task in Station m landen, die es nicht gibt.
2. Leere Mengen: max/min mit default=, damit kein if nötig ist.
3. Aktuelle Station herausnehmen:
   [s for s in range(lo, hi + 1) if s != station[j]]
   Das ergibt nur bei lo == hi eine leere Liste, weil die aktuelle
   Station immer im Bereich liegt → dann None.
4. Bei None wird ein anderer Task gewählt, bis ein Shift möglich ist
   (mit Obergrenze an Versuchen). So hat jede Temperaturstufe gleich
   viele echte Züge.
`

`python
def bounds(j: int,
           station: dict[int, int],
           pred: defaultdict[int, list[int]],
           succ: defaultdict[int, list[int]],
           m: int) -> tuple[int, int]:
    lo: int = max((station[p] for p in pred[j]), default=0)
    hi: int = min((station[s] for s in succ[j]), default=m - 1)
    return lo, hi
`

`
Tests (m = 7, Stationen ab 0):
- Task mit Vorgängern in 0, 1 und Nachfolgern in 4, 6 → (1, 4)
- Task ohne Vorgänger, Nachfolger in 2               → (0, 2)
- Task ohne Nachfolger, Vorgänger in 2               → (2, 6)
`

Du hast heute viel geschafft, obwohl es dir nicht gut ging. Gönn dir jetzt eine Pause.
```
---

promt:
> das läuft, jetzt soll ich die shift_neighbor funktion schreiben :

"Nächster Schritt: der Shift
Schreib `shift_neighbor(solution, pred, succ, m, rng)`. Sie

* wählt einen zufälligen Task,
* berechnet mit `bounds` den Bereich,
* wählt eine andere Station daraus,
* gibt eine neue Lösung zurück, die zulässig ist.

Dabei gilt:

* Die alte Lösung bleibt unverändert. Welche Zeile kopiert sie, und wie testest du, dass wirklich nichts an ihr verändert wurde?
* `rng` ist ein Objekt vom Typ `random.Random`, das den Seed trägt. Warum übergibst du es als Parameter und rufst nicht einfach `random.choice` auf? Denk an die zwei SA-Läufe pro Instanz und an die Wiederholbarkeit.
* Wähl den Task zufällig: Wie sorgst du dafür, dass die Wahl bei gleichem Seed immer gleich ausfällt? Hilft es, wenn du die Tasks zuerst sortierst?

Teste so: Ruf die Funktion 1000-mal in einer Schleife mit der RPW-Lösung von vorhin auf. Prüf dann bei jedem Ergebnis, ob alle Vorränge eingehalten sind und ob sich genau ein Task geändert hat. Was ist die einfachste Art, beides zu prüfen? Schreib dafür gleich `is_feasible` als eigene Funktion, du brauchst sie später auch für die Evaluation und für den Export.
Zeig mir `shift_neighbor`, `is_feasible` und das Ergebnis des 1000er-Tests."


antwort: `6Tb7yG5u`
```markdown
Ja, machen wir. Gleiche Methode wie vorhin: eine Frage nach der anderen.

**Worum es geht:** `shift_neighbor` nimmt eine Lösung, verschiebt **einen** Task in eine andere erlaubte Station und gibt die neue Lösung zurück. `bounds` hast du schon, das ist der schwierigste Teil. Der Rest ist Zusammenbauen.

**Schritt 1: Die alte Lösung nicht verändern**

Deine Lösung ist ein Dictionary, zum Beispiel `{1: 0, 2: 1, 3: 2}`. Wenn du schreibst:
`python
neu = solution
neu[3] = 4
`
dann ist **auch `solution` verändert**. `neu` ist kein neues Dictionary, sondern nur ein zweiter Name für dasselbe.

SA braucht aber die alte Lösung noch, falls die neue schlechter ist und abgelehnt wird. Deshalb musst du eine **Kopie** machen.

**Frage an dich:** Kennst du eine Methode, mit der man ein Dictionary in Python kopiert? (Tipp: Sie heißt fast genau so, wie man es auf Deutsch sagen würde.)
```
---

promt:
> ein dictionary hat eine methode namen .copy()
etwas so laut geeksforgeeks
thisdict = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}
mydict = thisdict.copy()
print(mydict)


antwort: `CkeFQguv`
```markdown
Genau, `.copy()` ist richtig. In deiner Funktion also:
`python
neu = solution.copy()
`
Das reicht hier, weil die Werte nur Zahlen sind.

**Wie testest du, dass die alte Lösung gleich bleibt?** Du merkst dir vorher eine Kopie und vergleichst danach:
`python
vorher = rpw_solution.copy()
shift_neighbor(rpw_solution, pred, succ, m, rng)
assert rpw_solution == vorher
`
Wenn hier kein Fehler kommt, wurde die alte Lösung nicht verändert.

**Schritt 2: Warum `rng` als Parameter?**

Es gibt zwei Arten, Zufall zu benutzen:
`python
import random
random.choice(liste)      # A: der globale Zufall von Python

rng = random.Random(42)   # B: ein eigener Zufallsgenerator mit Seed 42
rng.choice(liste)
`

Bei **A** teilen sich alle Teile deines Programms denselben Zufall. Wenn irgendwo anders auch `random` benutzt wird, verschiebt sich alles, und du bekommst bei einem neuen Start andere Ergebnisse.

Bei **B** hat jeder Lauf seinen **eigenen** Generator mit eigenem Seed.

**Frage an dich:** Du machst zwei SA-Läufe pro Instanz. Was willst du, wenn du Lauf 1 morgen nochmal startest: dasselbe Ergebnis wie heute oder ein anderes? Und wie hilft dir B dabei?
```
---

promt:
> also mit B kann ich überall meinen seed angeben zb über ein konfigurations-objekt was bei einem lauf angegeben wird und dann sozusagen alle bereiche mit dem selben seed bedient


antwort: `rSEmLsot`
```markdown
Ja, fast genau. Der Seed steht an **einer** Stelle, zum Beispiel in deiner Konfiguration, und daraus wird `rng` gebaut und überall durchgereicht. Dann gilt:

- **Gleicher Seed → gleiches Ergebnis**, auch morgen. Das nennt man Wiederholbarkeit, und deine Professorin kann es dadurch nachprüfen.
- Bei **zwei Läufen** gibst du jedem Lauf **seinen eigenen** `rng` mit einem anderen Seed, zum Beispiel 1 und 2. Dann sind die Läufe verschieden, aber jeder für sich wiederholbar. Und sie stören sich nicht gegenseitig.

**Schritt 3: Den Task zufällig wählen**

Du willst aus allen Tasks einen zufällig nehmen:
`python
j = rng.choice(list(solution))
`
`list(solution)` gibt die Tasks in der Reihenfolge, in der sie **ins Dictionary eingefügt** wurden. Diese Reihenfolge hängt davon ab, wie die Lösung gebaut wurde. Wenn sich daran mal etwas ändert, ist die Liste anders sortiert, und `rng.choice` trifft trotz gleichem Seed einen anderen Task.

**Frage an dich:** Wie kannst du dafür sorgen, dass die Liste der Tasks **immer** in derselben Reihenfolge ist, egal wie das Dictionary gebaut wurde?
```
