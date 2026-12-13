# TodoApp: Meine Aufgabenliste (Git-Projekt)

Eine kleine Aufgabenliste zum Üben von Git.

## Szenario 1: Ein neues Projekt erstellen

**Was ist der Unterschied zwischen Working Directory, Staging Area und Repository?**
- Working Directory: der Projektordner mit den Dateien, so wie ich sie gerade bearbeite. Änderungen sind hier für Git noch nicht gesichert.
- Staging Area: ein Vorbereitungsbereich. Hier wird festgelegt, welche Änderungen in den nächsten Commit kommen.
- Repository (Ordner .git): die gespeicherte Versionsgeschichte, also alle Commits.

**Warum müssen Dateien vor einem Commit mit git add vorgemerkt werden?**
Damit ich selbst bestimmen kann, was in einen Commit kommt. So lassen sich zusammengehörige Änderungen in einem Commit bündeln und unfertige Änderungen auslassen. Die Commits bleiben dadurch klein und nachvollziehbar.

**Welche Informationen werden in einem Commit gespeichert?**
Der Stand aller Dateien zu diesem Zeitpunkt, eine eindeutige Commit-ID (Hash), Autor mit Name und E-Mail, Datum und Uhrzeit, die Commit-Nachricht und ein Verweis auf den vorherigen Commit.

## Szenario 2: Änderungen nachvollziehen

**Was zeigt git diff an?**
Zeilenweise die Unterschiede zwischen dem Working Directory und der Staging Area, also alle Änderungen, die noch nicht mit git add vorgemerkt wurden. Hinzugefügte Zeilen sind mit + markiert, entfernte mit -.

**Worin unterscheiden sich git diff und git diff --staged?**
git diff vergleicht das Working Directory mit der Staging Area (noch nicht vorgemerkte Änderungen). git diff --staged vergleicht die Staging Area mit dem letzten Commit, zeigt also genau das, was im nächsten Commit enthalten sein wird.

**Warum sind aussagekräftige Commit-Nachrichten wichtig?**
Sie machen die Versionsgeschichte lesbar. Man erkennt, was und warum geändert wurde, findet Fehler schneller und kann Änderungen später gezielt zurücknehmen. Auch andere Entwickler im Team verstehen so den Projektverlauf.

## Szenario 3: Einen Fehler rückgängig machen

**Was ist der Unterschied zwischen git restore und git restore --staged?**
git restore <Datei> verwirft die Änderungen im Working Directory und stellt die Datei auf den Stand der Staging Area bzw. des letzten Commits zurück. Der Inhalt der Datei wird dabei überschrieben. git restore --staged <Datei> nimmt eine Datei wieder aus der Staging Area heraus. Der Inhalt der Datei im Working Directory bleibt dabei unverändert, es geht also nichts verloren.

**Welche Änderungen gehen beim Wiederherstellen einer Datei verloren?**
Beim Wiederherstellen mit git restore gehen alle noch nicht committeten Änderungen an dieser Datei verloren. Sie sind nirgends gespeichert und lassen sich nicht zurückholen. Bereits committete Änderungen bleiben in der Versionsgeschichte erhalten.

## Szenario 4: Ein neues Feature entwickeln (Branching)

**Warum verwendet man Branches?**
Mit Branches kann man unabhängig vom Hauptstand arbeiten. Neue Funktionen, Fehlerbehebungen oder Experimente entstehen auf einer eigenen Entwicklungslinie, ohne die stabile Version (main) zu verändern. Mehrere Personen können so parallel arbeiten.

**Was passiert mit den Dateien beim Wechsel zwischen Branches?**
Git ersetzt die Dateien im Working Directory durch den Stand des Ziel-Branches. Dateien, die sich unterscheiden, werden dabei automatisch angepasst. Die Änderungen des anderen Branches gehen nicht verloren, sie bleiben in dessen Commits gespeichert. Nicht committete Änderungen, die mit dem Wechsel in Konflikt stehen, verhindern den Wechsel.

**Welche Vorteile bietet die Entwicklung neuer Funktionen in eigenen Branches?**
Der Hauptbranch bleibt stabil und lauffähig. Unfertige Funktionen stören niemanden. Änderungen lassen sich isoliert prüfen und bei Bedarf einfach verwerfen. Außerdem ist die Historie je Funktion übersichtlich.

## Szenario 5: Das neue Feature integrieren (Merge)

**Was passiert bei einem Merge?**
Beim Merge führt Git die Änderungen eines Branches in einen anderen zusammen. Haben sich beide Branches seit der Abzweigung verändert, erstellt Git einen Merge-Commit mit zwei Vorgängern und kombiniert die Änderungen automatisch. Bei widersprüchlichen Änderungen entsteht ein Merge-Konflikt, der manuell gelöst werden muss.

**Was versteht man unter einem Fast-Forward-Merge?**
Hat der Ziel-Branch (hier main) seit der Abzweigung keine neuen Commits bekommen, muss Git nichts zusammenführen. Es setzt den Zeiger von main einfach auf den letzten Commit des Feature-Branches vor. Es entsteht kein Merge-Commit, und die Historie bleibt linear.

**Warum kann ein Branch nach einem erfolgreichen Merge gelöscht werden?**
Ein Branch ist nur ein beweglicher Zeiger auf einen Commit. Nach dem Merge sind alle Commits des Features über main erreichbar und bleiben in der Historie erhalten. Beim Löschen wird nur der Zeiger entfernt, nicht die Commits. git branch -d löscht außerdem nur Branches, die vollständig gemergt sind.

## Szenario 6: Einen Merge-Konflikt lösen

**Wann entsteht ein Merge-Konflikt?**
Ein Merge-Konflikt entsteht, wenn zwei Branches seit ihrer gemeinsamen Ausgangsversion dieselbe Stelle einer Datei unterschiedlich geändert haben und Git nicht automatisch entscheiden kann, welche Änderung gelten soll. Das passiert auch, wenn eine Datei in einem Branch geändert und im anderen gelöscht wurde.

**Wie kennzeichnet Git widersprüchliche Änderungen?**
Git schreibt Konfliktmarkierungen direkt in die Datei. Der Bereich nach der Markierung mit den sieben Zeichen < und dem Wort HEAD zeigt den Stand des aktuellen Branches. Dann folgt eine Trennzeile aus sieben Gleichheitszeichen, danach der Stand des einzufügenden Branches, abgeschlossen durch eine Zeile aus sieben Zeichen >. In git status erscheint die Datei unter Unmerged paths als both modified.

**Wie kann ein Merge-Konflikt aufgelöst werden?**
Die Datei wird manuell bearbeitet: Man entscheidet sich für eine der beiden Versionen oder kombiniert sie und entfernt dabei die Konfliktmarkierungen. Danach markiert man die Datei mit git add als gelöst und schließt den Merge mit git commit ab. Alternativ kann der Merge mit git merge --abort abgebrochen werden.

## Szenario 7: Einen Fehler in der Versionsgeschichte korrigieren

**Wie funktioniert git revert?**
git revert nimmt einen angegebenen früheren Commit und erzeugt einen neuen Commit, der genau die Änderungen dieses Commits wieder umkehrt. Hinzugefügte Zeilen werden entfernt, entfernte Zeilen wieder hinzugefügt. Der ursprüngliche fehlerhafte Commit bleibt dabei unverändert in der Historie erhalten.

**Warum wird beim Revert ein neuer Commit erzeugt?**
Git-Commits sind unveränderlich, die Historie wird nur fortgeschrieben und nicht umgeschrieben. Der neue Commit dokumentiert nachvollziehbar, dass und warum eine Änderung zurückgenommen wurde. Das ist vor allem wichtig, wenn der fehlerhafte Commit schon mit anderen geteilt wurde, weil deren Repositories dann weiterhin zur Historie passen.

**Was ist der Unterschied zwischen git revert und git reset?**
git revert legt einen neuen Commit an, der eine Änderung umkehrt, und lässt die bisherige Historie unangetastet. git reset verschiebt dagegen den Branch-Zeiger auf einen älteren Commit, wodurch spätere Commits aus der Historie des Branches verschwinden. Je nach Option (--soft, --mixed, --hard) bleiben die Änderungen im Staging-Bereich, im Arbeitsverzeichnis oder gehen verloren. Reset schreibt also die Historie um und ist bei bereits geteilten Commits problematisch, Revert ist dafür der sichere Weg.

## Szenario 8: Änderungen vorübergehend sichern (Stashing)

**Wozu dient git stash?**
git stash legt die noch nicht committeten Änderungen im Arbeitsverzeichnis und im Staging-Bereich in einem Zwischenspeicher ab und setzt das Arbeitsverzeichnis auf den Stand des letzten Commits zurück. Die Änderungen gehen dabei nicht verloren, sondern können mit git stash list angesehen und später wiederhergestellt werden.

**Wann ist Stashing sinnvoll?**
Stashing ist sinnvoll, wenn man mitten in einer unfertigen Arbeit steht und kurzfristig etwas anderes erledigen muss, zum Beispiel den Branch wechseln, einen dringenden Fehler beheben oder den neuesten Stand holen. Man möchte die halbfertigen Änderungen dann nicht als unfertigen Commit in die Historie schreiben.

**Was ist der Unterschied zwischen git stash apply und git stash pop?**
Beide Befehle stellen die zwischengespeicherten Änderungen im Arbeitsverzeichnis wieder her. git stash pop entfernt den Eintrag danach aus der Stash-Liste, git stash apply lässt ihn dort bestehen. Mit apply kann man dieselben Änderungen daher mehrfach oder auf mehreren Branches anwenden, mit pop räumt man den Zwischenspeicher gleich auf.

## Szenario 9: Mit einem Remote-Repository arbeiten

**Was ist der Unterschied zwischen einem lokalen und einem Remote-Repository?**
Das lokale Repository liegt auf dem eigenen Rechner. Dort entstehen Commits, und man kann damit auch ohne Internetverbindung arbeiten, es gehört zunächst nur einer Person. Ein Remote-Repository liegt auf einem Server (hier GitHub) und dient als gemeinsamer Austauschpunkt und als Sicherung. Änderungen gelangen nicht automatisch dorthin, sondern müssen mit git push übertragen und mit git fetch oder git pull geholt werden.

**Worin unterscheiden sich git fetch und git pull?**
git fetch lädt neue Commits aus dem Remote-Repository herunter und aktualisiert nur den Verweis origin/main, ändert aber weder den lokalen Branch noch die Dateien im Arbeitsverzeichnis. git pull führt zuerst ein fetch aus und führt die neuen Commits danach direkt in den aktuellen Branch zusammen (Merge). Dabei können Merge-Konflikte entstehen. Mit fetch kann man die Änderungen vorher in Ruhe ansehen.

**Was passiert bei git push?**
git push überträgt die lokalen Commits eines Branches auf das Remote-Repository und verschiebt dort den Branch auf den neuen Stand. Wurde auf dem Server inzwischen etwas geändert, das lokal fehlt, lehnt Git den Push ab, und man muss zuerst die Änderungen mit git pull holen. Beim ersten Push verknüpft die Option -u den lokalen Branch mit dem Remote-Branch, danach genügt git push.

## Szenario 10: Zusammenarbeit im Team (Pull Requests)

**Wie können mehrere Entwickler gleichzeitig an einem Projekt arbeiten?**
Jeder Entwickler klont das gemeinsame Remote-Repository und arbeitet lokal auf einem eigenen Branch an seiner Funktion. Die Commits werden mit git push auf das Remote-Repository übertragen und dort in den Hauptbranch integriert. Mit git fetch und git pull holt jeder regelmäßig den aktuellen Stand der anderen. Ändern zwei Personen dieselbe Stelle, muss ein Merge-Konflikt manuell gelöst werden. Durch getrennte Branches und kleine, klar beschriftete Commits wird das selten.

**Welche Aufgabe haben Pull Requests bzw. Merge Requests?**
Ein Pull Request ist ein Vorschlag, die Änderungen eines Branches in einen anderen Branch, meist main, zu übernehmen. Auf der Plattform lassen sich die geänderten Zeilen ansehen, kommentieren und freigeben (Code-Review), oft laufen dort auch automatische Tests. Erst nach der Prüfung wird gemergt. Pull Requests sichern so die Qualität und dokumentieren, wer was warum geändert hat.

**Warum sollte der Hauptbranch möglichst stabil bleiben?**
Der Hauptbranch ist die gemeinsame Basis, von der alle neue Branches abzweigen, und meist auch der Stand, der ausgeliefert wird. Ist dort fehlerhafter Code, erben ihn alle Entwickler mit ihren neuen Branches, und die Arbeit des ganzen Teams wird behindert. Deshalb gelangen nur geprüfte, funktionierende Änderungen über Pull Requests in main.
