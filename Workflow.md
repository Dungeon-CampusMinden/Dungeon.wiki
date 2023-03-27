Eine kurze Beschreibung wie der Workflow innerhalb des Projektes aussieht. 

## Issues erstellen
- Issues sind im Namen einen Präfix zuzuordnen
    - [GAME]
    - [DSL]
    - [API]
- Issues sind passenden Label und Project-Boards zuzuordnen
- Der Scope von Issues sollte 17 SHK-Stunden nicht überschreiten, besser sind maximal 10 SHK Stunden
- Issue-Beschreibungen sind mit dem Tag "#Time:" gefolgt vom geschätzten Aufwand abzuschließen
- Zu jedem Issue gehört implizit die Erstellung von Testfällen und das Anlegen/Uberarbeiten der Dokumentation
- Wenn die Arbeiten an einen Issue anfangen, wird der Status auf "In Progress" gesetzt. 
## Branching und PR Strategie 
- Der Name eines Branches beginnt mit den Kürzeln des Autoren gefolgt von einem `/` und dem Branchnamen
- Der Name eines PRs soll so formuliert sein, dass er machend ist (Anstelle von "Feature XYZ" "add Feature XYZ")
- Zu jedem PR gehört mindestens ein Issue
- Ein PR darf nicht zu viele Issues auf einmal beheben
- Im ersten Kommentar (der Beschreibung) sind die Issues aufgelistet, die in diesem PR gelöst werden (`fixes #XYZ`)
- Im ersten Kommentar soll eine kurzer aber prägnante Auflistung der getätigten Schritte zum lösen des Issues geschrieben werden
- PRs sind mit entsprechenden Label, Assignees und Project-Boards zu verknüpfen
- Noch nicht fertige PRs sind als Draft zu markieren

## Review Verfahren
- Erstes Review durch SHK
- Finales Review durch zuständigen WiMi