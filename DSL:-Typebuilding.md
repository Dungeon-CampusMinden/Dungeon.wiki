# Was bedeutet Typebuilding im Kontext der DSL?

Das Dungeon Framework verwendet einen komponentenbasierten Ansatz (vgl. [ECS](https://github.com/Programmiermethoden/Dungeon/wiki/ECS)), um Entitäten im
Level zu definieren. Die DSL ermöglicht das Definieren von Enitäten in textueller Form (TODO: hier dann Verweis auf DSL-Konzept-Wiki-Seite), indem für einen Entitätstypen festgelegt wird, welche Komponenten in ihm enthalten sein sollen. Hierbei können die Member des Komonenten konfiguriert werden. 

Ein Beispiel für einen Entitytypen names `my_object`, der ein `PositionComponent` und ein `AnimationComponent` hat, könnte so aussehen:

```
game_object my_object {
    position_component {},
    animation_component {
        idle_animation: "path/to/idle/frames"
    }
}
```

Diese Form der Entitätsdefinition erfordert eine Repräsentation der Komponententypen (welche als Java-Klassen im ECS definiert sind) im DSL Typsystem und eine Verbindung des DSL Typen mit der Java-Klasse, dessen DSL-Equivalent er ist.

TODO: Diagram, das zeigt, wie Java-Klasse und DSL-Datentyp zusammenhängen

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