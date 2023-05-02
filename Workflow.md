Eine kurze Beschreibung, wie der Workflow innerhalb des Projektes aussieht.

## Issues erstellen
- Issues sind im Namen einem Präfix zuzuordnen
    - [GAME]
    - [DSL]
    - [API]
- Issues sind passenden Labels und Project-Boards zuzuordnen.
- Der Scope von Issues sollte 17 SHK-Stunden nicht überschreiten, besser sind maximal 10 SHK-Stunden.
- Issue-Beschreibungen sind mit dem Tag "#Time:" gefolgt vom geschätzten Aufwand abzuschließen.
- Zu jedem Issue gehört implizit die Erstellung von Testfällen und das Anlegen/Überarbeiten der Dokumentation.
- Wenn die Arbeiten an einem Issue beginnen, wird der Status auf "In Progress" gesetzt.

## Branching- und PR-Strategie
- Der Name eines Branches beginnt mit den Kürzeln des Autors gefolgt von einem "/" und dem Branchnamen.
- Der Name eines PRs sollte so formuliert sein, dass er handlungsbasiert ist (anstelle von "Feature XYZ" "Add Feature XYZ").
- Zu jedem PR gehört mindestens ein Issue.
- Ein PR darf nicht zu viele Issues auf einmal beheben.
- Im ersten Kommentar (der Beschreibung) sind die Issues aufgelistet, die in diesem PR gelöst werden (`fixes #XYZ`).
- Im ersten Kommentar soll eine kurze, aber prägnante Auflistung der getätigten Schritte zum Lösen des Issues geschrieben werden.
- PRs sind mit entsprechenden Labels, Assignees und Project-Boards zu verknüpfen.
- Noch nicht fertige PRs sind als Draft zu markieren.

## Review-Schleife
- Verwendung von GitHub Codeowners zur klaren Zuordnung von Zuständigkeitsbereichen. Weitere Details finden Sie unter: https://github.com/Programmiermethoden/Dungeon/pull/482.
- Deaktivierung der GitHub-Einstellung, die es dem letzten Committer untersagt, ein (für einen Merge gültiges) Review zu erstellen. Dadurch können kleine Änderungen an PRs der SHKs von den WiMIs selbst durchgeführt werden.
- Sonderregel für @malt-r's PRs: @cagix oder @bcg7 reviewen oder der PR wird nach 2 Tagen "blind" gemerged.

## SHK-Review-Verfahren
- Erstes Review durch SHK.
- Finales Review durch zuständigen WiMi.