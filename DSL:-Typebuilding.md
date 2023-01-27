# Was bedeutet Typebuilding im Kontext der DSL?

- Verbindung zu [ECS](https://github.com/Programmiermethoden/Dungeon/wiki/ECS)
- Um ECS mäßig Entities über die DSL erstellen zu könenn, müssen die verwendeten Datentypen (für die zu verwendenden Komponenten) irgendwie "in" die DSL gebracht werden
- Eine Möglichkeit wäre hier gewesen, da eine riesige switch-case Anweisung zu bauen, die abhängig vom Datentypen einer Variable immer eine neue Instanz erstellt, das wäre allerdings mit sehr viel (Wartungs-)Aufwand verbunden gewesen
- Das wird aber durch TypeBuilder automatisiert und kann über Annotations konfiguriert werden

# Beispiel(e) aus User-Sicht

- wie werden die einzelnen Annotations verwendet und wie sieht das Ergebnis in der DSL aus?
- welche Einschränkungen gibt es

# Implementierung

## Beteiligte Klassen

- welche Klassen sind beteiligit und in welcher Relation stehen sie zueinander
- welche Funktion übernehmen die Klassen (das am besten sequentiell, also irgendwie an dem normalen Ablauf der Operationen ausgerichtet, beschreiben)

## Typadaptierung

- wie werden 'externe' Datentypen (die nicht direkt als DSL Typ eingebunden werden können) in der DSL zugänglich gemacht