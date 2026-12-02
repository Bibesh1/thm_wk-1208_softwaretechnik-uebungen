# Klassendiagramm des Terminplaners

Modelliert nach **Beschreibung 3** aus [`../fall.md`](../fall.md) (Aufgabe 3).

```mermaid
classDiagram
    direction LR

    class Person {
        <<abstract>>
        -kennung : String
        -name : String
    }

    class Lehrperson {
        -titel : String
    }

    class Studierende {
        -studiengang : String
    }

    class Sekretariat {
        -bezeichnung : String
        -raum : String
    }

    class Sprechstunde {
        -datum : Date
        -beginn : Time
        -ende : Time
        -ort : String
    }

    class Zeitfenster

    class Buchung {
        -zeitpunkt : DateTime
        -anliegen : String
    }

    Person <|-- Lehrperson
    Person <|-- Studierende

    Lehrperson "1" --> "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Buchung "0..*" -- "1" Studierende : nennt
    Sekretariat "1" --> "0..*" Lehrperson : betreut

    note for Person "Jede Person hat ein Hochschulkonto\nmit Kennung und Namen."
    note for Zeitfenster "In Beschreibung 3 ohne eigene Attribute;\ngehört zu genau einer Sprechstunde\nund wird mit ihr gelöscht."
```

## Begründung der Modellentscheidungen

- **Person** ist die gemeinsame Oberklasse von `Lehrperson` und
  `Studierende`, weil beide laut Beschreibung 3 ein Hochschulkonto mit
  Kennung und Namen besitzen. Sie ist abstrakt, weil im Terminplaner nur
  Lehrende oder Studierende auftreten.
- **Sekretariat** erbt nicht von `Person`: Es hat laut Beschreibung 3 eine
  Bezeichnung und einen Raum, aber kein Hochschulkonto. Es ist damit eine
  organisatorische Einheit, keine Person.
- **Sprechstunde ◆— Zeitfenster** ist eine Komposition, weil ein Zeitfenster
  „mit ihr gelöscht" wird. Die Sprechstunde besteht aus mindestens einem
  Zeitfenster (`1..*`).
- **Zeitfenster — Buchung** ist eine einfache Assoziation mit `0..1` auf der
  Buchungsseite: höchstens eine Buchung je Zeitfenster, aber nicht jede
  Buchung ist Pflicht. Eine Löschweitergabe ist nicht beschrieben.
- **Buchung → Studierende** mit `0..*` auf der Buchungsseite: Eine Buchung
  nennt genau eine Studentin oder einen Studenten; eine Person kann
  mehrere Buchungen haben.
- **Sekretariat → Lehrperson** mit `0..*` auf der Lehrpersonenseite und
  `0..1` auf der Sekretariatsseite: Ein Sekretariat betreut mehrere
  Lehrende, jede Lehrperson wird von höchstens einem Sekretariat betreut.
- **Operationen** sind bewusst weggelassen. Beschreibung 3 beschreibt die
  Daten des Terminplaners; das Verhalten steht in den Beschreibungen 1, 2
  und 4.
