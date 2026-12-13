# TodoApp: Meine Aufgabenliste (Git-Projekt)

Eine kleine Aufgabenliste, mit der wir in der UE Software Engineering Git durchspielen.

## Szenario 1: Ein neues Projekt erstellen

**Was ist der Unterschied zwischen Working Directory, Staging Area und Repository?**
Das Working Directory ist einfach mein Projektordner, so wie die Dateien gerade auf der Platte liegen. Da sind meine Änderungen noch nicht sicher. Die Staging Area ist eine Art Wartebereich: dort sammle ich, was in den nächsten Commit soll. Ins Repository (der .git-Ordner) kommt erst, was ich wirklich committet habe, also die komplette Geschichte des Projekts.

**Warum müssen Dateien vor einem Commit mit git add vorgemerkt werden?**
Weil ich dadurch selbst aussuche, was in den Commit gehört. Oft sind nicht alle Änderungen am Projekt fertig, und ich will nicht alles in einen Topf werfen. So bleiben die Commits klein und ich kann später nachvollziehen, was zusammengehört.

**Welche Informationen werden in einem Commit gespeichert?**
Ein Commit zeigt auf den gespeicherten Stand aller Dateien, dazu kommen die Commit-ID, Autor, Zeit, die Nachricht und ein Zeiger auf den vorherigen Commit. Deswegen hängt alles miteinander zusammen.

## Szenario 2: Änderungen nachvollziehen

**Was zeigt git diff an?**
git diff zeigt mir zeilenweise, was ich geändert habe, ohne es schon mit git add vorzumerken. Neue Zeilen stehen mit + da, weggefallene mit -.

**Worin unterscheiden sich git diff und git diff --staged?**
git diff vergleicht meinen Arbeitsordner mit der Staging Area, also alles, was ich noch nicht vorgemerkt habe. git diff --staged zeigt, was schon vorgemerkt ist und gleich committet würde.

**Warum sind aussagekräftige Commit-Nachrichten wichtig?**
"Weiter" sagt mir drei Monate später gar nichts. An einer guten Nachricht sehe ich, was und warum ich geändert habe. So finde ich Fehler schneller und kann genau die richtige Änderung zurücknehmen. Im Team ist das natürlich noch wichtiger.

## Szenario 3: Einen Fehler rückgängig machen

**Was ist der Unterschied zwischen git restore und git restore --staged?**
git restore <Datei> wirft meine Änderungen an der Datei weg, die Datei landet wieder auf dem Stand der Staging Area bzw. des letzten Commits. git restore --staged <Datei> nimmt die Datei nur aus der Staging Area raus. Meine Arbeit im Arbeitsordner bleibt dabei erhalten, es passiert also nichts kaputt.

**Welche Änderungen gehen beim Wiederherstellen einer Datei verloren?**
Alles, was ich an der Datei geändert, aber noch nicht committet habe. Das ist nirgends gespeichert und weg. Committetes passiert in der Historie, das kann git restore mir nicht nehmen.

## Szenario 4: Ein neues Feature entwickeln (Branching)

**Warum verwendet man Branches?**
Weil ich nicht mitten im stabilen Stand experimentieren will. Auf einem eigenen Branch baue ich eine Funktion, und main bleibt so lange in Ordnung, bis die Sache passt. Und mehrere Leute können gleichzeitig arbeiten.

**Was passiert mit den Dateien beim Wechsel zwischen Branches?**
Git tauscht die Dateien im Ordner auf den Stand des Ziel-Branches aus. Nichts geht verloren, die andere Arbeit liegt ja in deren Commits. Nur wenn ich noch nicht committete Änderungen habe, die dem Wechsel in die Quere kommen, verweigert Git den Wechsel.

**Welche Vorteile bietet die Entwicklung neuer Funktionen in eigenen Branches?**
main bleibt stabil, halbfertige Sachen stören niemanden, und ich kann die Funktion isoliert testen. Wenn sie doch nicht passt, lösche ich den Branch einfach, ohne dass im Hauptprojekt etwas aufräumen muss.

## Szenario 5: Das neue Feature integrieren (Merge)

**Was passiert bei einem Merge?**
Git führt die Änderungen des einen Branches in den anderen über. Wenn beide seit der Abzweigung eigene Commits haben, baut Git einen Merge-Commit mit zwei Vorgängern und kombiniert die Änderungen automatisch. Nur wenn beide an derselben Stelle unterschiedlich gedreht haben, gibt es einen Konflikt, den ich selbst lösen muss.

**Was versteht man unter einem Fast-Forward-Merge?**
Wenn main seit der Abzweigung stehen geblieben ist, muss Git gar nichts kombinieren. Es schiebt den main-Zeiger einfach auf den letzten Commit des Feature-Branches. Schneller und die Historie bleibt eine gerade Linie, ohne Merge-Commit.

**Warum kann ein Branch nach einem erfolgreichen Merge gelöscht werden?**
Ein Branch ist nur ein Zeiger auf einen Commit, keine eigene Aufbewahrung. Nach dem Merge sind alle Commits über main erreichbar, der Zeiger kann also weg. git branch -d löscht sowieso nur, wenn wirklich alles drin steckt.

## Szenario 6: Einen Merge-Konflikt lösen

**Wann entsteht ein Merge-Konflikt?**
Wenn zwei Branches nach der Abzweigung dieselbe Stelle in einer Datei verschieden geändert haben. Git rät nicht, welche Version stimmen soll, und gibt die Entscheidung an mich ab. Auch wenn ein Branch die Datei löscht und der andere sie ändert, gibt es Konflikt.

**Wie kennzeichnet Git widersprüchliche Änderungen?**
In der Datei stehen Markierungen: zwischen <<<<<<< HEAD und ======= mein aktueller Stand, zwischen ======= und >>>>>>> die andere Seite. git status zeigt die Datei als both modified unter den nicht zusammengeführten Pfaden.

**Wie kann ein Merge-Konflikt aufgelöst werden?**
Ich öffne die Datei, entscheide mich für eine Version oder mische beide, und nehme die Markierungen raus. Dann git add auf die Datei, damit Git sie als gelöst sieht, und git commit schließt den Merge ab. Wenn mir das Ganze zu viel wird, kann ich mit git merge --abort auch ganz abbrechen.

## Szenario 7: Einen Fehler in der Versionsgeschichte korrigieren

**Wie funktioniert git revert?**
git revert schaut sich einen älteren Commit an und baut einen neuen Commit, der genau das Gegenteil davon macht. Was der alte Commit hinzugefügt hat, verschwindet, was er gelöscht hat, kommt zurück. Der fehlerhafte Commit selbst bleibt stehen.

**Warum wird beim Revert ein neuer Commit erzeugt?**
Weil Git die Historie nicht umschreibt. Die Umkehrung als eigener Commit bleibt sichtbar, man sieht also Fehler UND Korrektur. Und wer den alten Commit schon geholt hat, dessen Historie passt weiterhin.

**Was ist der Unterschied zwischen git revert und git reset?**
Revert kehrt eine Änderung mit einem neuen Commit um, die Historie bleibt, wie sie ist. Reset schiebt den Branch-Zeiger zurück, die späteren Commits sind aus der Geschichte raus, und je nach Option landen die Änderungen noch im Staging-Bereich oder im Arbeitsordner oder sind weg. Bei Commits, die schon woanders sind, ist Reset heikel, da ist Revert der sichere Weg.

## Szenario 8: Änderungen vorübergehend sichern (Stashing)

**Wozu dient git stash?**
git stash packt meine unfertigen Änderungen (Arbeitsordner und Staging Area) kurz weg und setzt den Ordner auf den letzten Commit zurück. Mit git stash list sehe ich, was drin liegt, und hole es später zurück.

**Wann ist Stashing sinnvoll?**
Wenn ich mitten in der Arbeit stecke und schnell etwas anderes erledigen muss, zum Beispiel den Branch wechseln oder einen schnellen Fix machen. Für halbfertige Arbeiten will ich keinen Commit in der Historie hinterlassen.

**Was ist der Unterschied zwischen git stash apply und git stash pop?**
Beide holen die Änderungen zurück. pop löscht den Eintrag danach aus der Liste, apply lässt ihn drin. apply ist praktisch, wenn ich dieselben Änderungen mehrmals brauche, pop, wenn eh alles erledigt ist.

## Szenario 9: Mit einem Remote-Repository arbeiten

**Was ist der Unterschied zwischen einem lokalen und einem Remote-Repository?**
Mein lokales Repository liegt auf meinem Rechner, damit arbeite ich auch ohne Internet. Das Remote-Repository liegt bei GitHub, ist der gemeinsame Stand für alle und zugleich die Sicherung. Automatisch tauschen die beiden nichts, dafür sind push und pull da.

**Worin unterscheiden sich git fetch und git pull?**
fetch lädt nur die neuen Commits herunter und aktualisiert origin/main, meine Dateien bleiben unberührt. pull macht fetch und fügt die neuen Commits sofort in meinen aktuellen Branch ein, dabei kann auch ein Konflikt rauskommen. Mit fetch kann ich mir den fremden Stand also erst anschauen.

**Was passiert bei git push?**
Git schickt meine fehlenden Commits zum Remote und schiebt den Branch dort nach vorne. Hat der Server unterdessen neue Commits, die mir fehlen, lehnt Git ab, und ich muss erst pullen. Mit -u merkt sich Git beim ersten Mal, welcher Remote-Branch gemeint ist.

## Szenario 10: Zusammenarbeit im Team (Pull Requests)

**Wie können mehrere Entwickler gleichzeitig an einem Projekt arbeiten?**
Genau so, wie wir es gemacht haben: Das Remote-Repository ist der Treffpunkt, jeder klont es und arbeitet auf einem eigenen Branch an seiner Funktion. Lukas hat kategorien.txt gemacht, ich termine.txt, dadurch gab es keine Überschneidung. Wer fertig ist, pusht seinen Branch und stellt ihn über einen Pull Request zur Diskussion. Mit fetch und pull hole ich regelmäßig, was die anderen schon geliefert haben. Wenn sich zwei trotzdem in dieselbe Zeile verhaken, bleibt nur das manuelle Auflösen des Konflikts.

**Welche Aufgabe haben Pull Requests bzw. Merge Requests?**
Ein Pull Request ist im Grunde die Bitte, meinen Branch-Stand in main zu übernehmen. Vorher können alle den Diff ansehen, kommentieren und mit dem Approve freigeben, bei uns war das genau umgekehrt: Lukas hat meinen PR geprüft und ich seinen. Erst danach wird gemergt. Der Nebeneffekt ist, dass man später sieht, wer wann warum etwas geändert hat.

**Warum sollte der Hauptbranch möglichst stabil bleiben?**
Weil jeder neue Branch von main abzweigt. Wenn dort kaputter Code liegt, ziehen sich alle das ein, und im Ernstfall ist das auch der Stand, der ausgeliefert würde. Mit den PRs stellt man sicher, dass da nur nach Prüfung etwas landet.
