# Klassendiagramm des Terminplaners — nach meinen Regeln

Modelliert nach **Beschreibung 3** aus [`../fall.md`](../fall.md) und
gezeichnet nach dem Abschnitt
[„Meine Regeln für Datenmodelle“](vergleich.md#meine-regeln-für-datenmodelle).

```mermaid
classDiagram
    direction LR

    class Person {
        kennung : Kennung
        name : Name
    }

    class Lehrperson {
        titel : Titel
    }

    class Studierende {
        studiengang : Studiengang
    }

    class Sekretariat {
        bezeichnung : Bezeichnung
        raum : Raum
    }

    class Sprechstunde {
        datum : Datum
        beginn : Uhrzeit
        ende : Uhrzeit
        ort : Ort
    }

    class Zeitfenster

    class Buchung {
        zeitpunkt : Zeitpunkt
        anliegen : Anliegen
    }

    Person <|-- Lehrperson
    Person <|-- Studierende

    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Buchung "0..*" -- "1" Studierende : nennt
    Sekretariat "0..1" -- "0..*" Lehrperson : betreut
```

## Wie die Regeln im Diagramm umgesetzt sind

- **Fachliche Typen:** Jedes Attribut steht als `Name : Typ` mit einem Typ
  aus dem Fachgebiet (`Kennung`, `Name`, `Titel`, `Studiengang`, `Datum`,
  `Uhrzeit`, `Ort`, `Zeitpunkt`, `Anliegen`, `Bezeichnung`, `Raum`).
  Technische Typen wie `String`, `Date`, `Time` oder `DateTime` kommen nicht
  vor.
- **Keine künstlichen Schlüssel:** Es gibt kein `id`-Attribut. Die
  `kennung` der Person steht ausdrücklich im Text.
- **Nur was im Text steht:** Sieben Klassen, ihre Attribute und die
  Beziehungen aus Beschreibung 3. Keine Operationen, keine
  `<<abstract>>`-Markierung und keine Sichtbarkeitszeichen.
- **Multiplizitäten an beiden Enden:** `1` zu `0..*` bei Lehrperson und
  Sprechstunde, `1` zu `1..*` bei Sprechstunde und Zeitfenster, `1` zu
  `0..1` bei Zeitfenster und Buchung, `0..*` zu `1` bei Buchung und
  Studierende sowie `0..1` zu `0..*` bei Sekretariat und Lehrperson.
- **Komposition:** `Sprechstunde *-- Zeitfenster` trägt die ausgefüllte
  Raute auf der Seite der Sprechstunde, weil ein Zeitfenster zu genau einer
  Sprechstunde gehört und mit ihr gelöscht wird.
- **Oberklasse:** `Kennung` und `Name` stehen einmal in `Person`;
  `Lehrperson` und `Studierende` erben über einen Vererbungspfeil davon.
  `Sekretariat` erbt nicht, weil es laut Text kein Hochschulkonto hat.

## Offene Punkte im Text

- `Zeitfenster` hat in Beschreibung 3 kein eigenes Attribut. Der Text nennt
  nur die Zugehörigkeit zur Sprechstunde; Attribute wie Beginn und Ende
  ergeben sich erst aus Beschreibung 1 und 4 und sind deshalb bewusst
  weggelassen.
- Für die Gegenrichtung von `Buchung` nach `Studierende` sagt der Text nur,
  dass eine Buchung genau eine Studentin oder einen Studenten nennt. Dass
  eine Person mehrere Buchungen haben kann, schränkt der Text nicht ein;
  dafür steht `0..*`.
