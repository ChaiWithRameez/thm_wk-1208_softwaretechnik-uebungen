# Klassendiagramm nach meinen Datenmodell-Regeln

Modell zu Beschreibung 3 („Die Daten des Terminplaners“), erstellt nach den
Regeln aus `vergleich.md`: nur fachliche Datentypen, keine erfundenen
Klassen, Attribute oder Operationen, an jedem Beziehungsende eine explizite
Multiplizität, und `Zeitfenster` als Komposition von `Sprechstunde`
(„wird mit ihr gelöscht“).

```mermaid
classDiagram
    class Person

    class Hochschulkonto {
        +kennung : Kennung
        +name : Name
    }

    class Lehrende {
        +titel : Titel
    }

    class Studierende {
        +studiengang : Studiengang
    }

    class Sprechstunde {
        +datum : Datum
        +beginn : Uhrzeit
        +ende : Uhrzeit
        +ort : Ort
    }

    class Zeitfenster

    class Buchung {
        +zeitpunkt : Zeitpunkt
        +anliegen : Anliegen
    }

    class Sekretariat {
        +bezeichnung : Bezeichnung
        +raum : Raum
    }

    Person <|-- Lehrende
    Person <|-- Studierende
    Person "1" -- "1" Hochschulkonto : hat

    Lehrende "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Studierende "1" -- "0..*" Buchung : bucht
    Lehrende "0..1" -- "1..*" Sekretariat : wird betreut von
```

## Begründung der Multiplizitäten

| Beziehung | Multiplizität | Stelle in Beschreibung 3 |
|---|---|---|
| Person – Hochschulkonto | 1 zu 1 | „Jede Person … hat ein Hochschulkonto“ |
| Lehrende – Sprechstunde | 1 zu 0..* | „beliebig viele Sprechstunden … genau einer Lehrperson“ |
| Sprechstunde – Zeitfenster | 1 zu 1..* (Komposition) | „mindestens einem Zeitfenster … wird mit ihr gelöscht“ |
| Zeitfenster – Buchung | 1 zu 0..1 | „höchstens eine Buchung“ |
| Studierende – Buchung | 1 zu 0..* | „Eine Buchung nennt die Studentin oder den Studenten“ |
| Lehrende – Sekretariat | 0..1 zu 1..* | „betreut mehrere Lehrende … höchstens einem Sekretariat“ |
