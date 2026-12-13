# TodoApp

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
