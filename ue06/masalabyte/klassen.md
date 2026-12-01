# Klassendiagramm — Beschreibung 3 (Daten des Terminplaners)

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
    Sekretariat "0..1" -- "1..*" Lehrende : betreut
```
