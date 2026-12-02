# Von Hand und mit dem Agenten — Terminplaner für die THM

<!-- Aufgaben 1 bis 4 des Übungsblatts und „Vor der nächsten Vorlesung“.
     Ersetzen Sie jedes „…“ durch Ihre Angabe und fügen Sie so viele
     Zeilen hinzu, wie Sie benötigen. Löschen Sie die Kommentare, sobald
     Sie fertig sind. -->

## Aufgabe 1 — Use-Case-Diagramm

<!-- Schritt 5: Was hat der Agent anders gemacht als Sie? Achten Sie auf
     Erfundenes und Fehlendes, Use-Case oder Schritt, «include» und
     «extend», den Anmeldedienst. -->

- Erfundenes und Fehlendes: Der Agent hat einen Use-Case mehr als ich: „Benachrichtigen“. Er hat ihn nicht erfunden. Im Text steht, dass der Terminplaner beim Absagen alle Gebuchten benachrichtigt und beim Stornieren die Lehrperson. Ich habe das in meiner Zeichnung vergessen. Die vier Akteure und die anderen Use-Cases sind gleich. Nur die Namen sind ein bisschen anders, zum Beispiel „Mit Hochschulkonto anmelden“ und „Anmelden“.
- Use-Case oder Schritt: Sechs Ovale sind echte Use-Cases: anlegen, buchen, stornieren, Warteliste, absagen und iCal herunterladen. „Anmelden“ ist nur ein Schritt. Niemand benutzt den Terminplaner nur, um sich anzumelden. Man meldet sich vorher an, wenn man bucht, storniert, anlegt oder absagt. Der Agent hat „Anmelden“ trotzdem als Use-Case mit «include» gezeichnet. Das ist nicht falsch, aber das Diagramm wird dadurch voller. „Benachrichtigen“ ist kein eigenes Ziel von einem Akteur. Zwei Use-Cases brauchen es aber, deshalb darf es ein eigenes Oval sein.
- «include» und «extend»: Die «include»-Pfeile vom Agenten zeigen in die richtige Richtung. Sie gehen vom Use-Case, der etwas braucht, zum eingebundenen Use-Case. Die Benachrichtigung passiert immer, wenn man absagt oder storniert, also passt «include». Der «extend»-Pfeil von „Auf die Warteliste setzen lassen“ zu „Zeitfenster buchen“ zeigt auch richtig. Aber der Erweiterungspunkt „Sprechstunde ausgebucht“ fehlt im Diagramm. Er steht nur als Kommentar im Code.
- Der Anmeldedienst: Der Agent hat den Anmeldedienst als Akteur außerhalb vom Kasten gezeichnet. Das ist richtig. Der Anmeldedienst ist ein System außerhalb vom Terminplaner und arbeitet mit ihm zusammen.

**Meine Korrektur in `usecase.puml`:** Ich habe den Erweiterungspunkt an den «extend»-Pfeil geschrieben. Die Zeile heißt jetzt `UC_Warteliste ..> UC_Buchen : <<extend>>\n[Erweiterungspunkt: Sprechstunde ausgebucht]`. Warum: Die Warteliste kommt nur vor, wenn die Sprechstunde ausgebucht ist. Diese Bedingung muss man im Bild sehen und nicht nur im Kommentar. Ich habe es selbst im Text geändert und nicht mit dem Agenten.

<!-- Schritt 6: was Sie selbst im Text geändert haben und warum. -->

## Aufgabe 2 — Aktivitätsdiagramm

<!-- Schritt 4: Was stimmte am Diagramm des Agenten nicht, und was haben
     Sie verbessert? -->

- Bahnen und Start/Ende: Beide Diagramme haben die zwei Bahnen „Studentin“ und „Terminplaner“, und alle Aktionen stehen in der gleichen Bahn. Beide haben einen Startknoten und einen Endknoten.
- Verzweigung und Rückweg: Bei „bereits angemeldet?“ kommen „ja“ und „nein“ in beiden Diagrammen wieder zusammen. Der Rückweg bei „vergeben“ führt in beiden Diagrammen zu „Freie Zeitfenster anzeigen“. Das passt zum Text.
- Gabelung und Vereinigung: Beide Diagramme haben die drei Aktionen nach „Buchung eintragen“ mit Gabelung und Vereinigung. Der Agent hat dicke Balken gezeichnet, ich dünne Linien.
- Fehlende Aktionen bei mir: In meiner Zeichnung fehlt „Anliegen eintragen“. Auch die Aktion „Prüfen, ob das Zeitfenster noch frei ist“ fehlt. Ich habe nur die Entscheidung gezeichnet.
- Fehler in meiner Zeichnung: Von „Zeitfenster auswählen“ geht kein Pfeil weg. Es ist eine Sackgasse. Außerdem kommt die Prüfung „vergeben / frei“ in meiner Zeichnung direkt nach „Freie Zeitfenster anzeigen“. Im Text prüft der Terminplaner erst, nachdem die Studentin ein Zeitfenster gewählt und ihr Anliegen eingetragen hat. Vom Merge nach der Anmeldung gehen bei mir außerdem zwei Pfeile weg.
- Was beim Agenten anders ist: Bei ihm ist die Reihenfolge richtig: anzeigen, auswählen, Anliegen eintragen, prüfen, dann buchen. Er hat die Schleife mit einer Wiederholung gezeichnet („repeat“), damit „Freie Zeitfenster anzeigen“ nur einmal im Diagramm steht.

**Die Änderung um die Warteliste:** Der Agent hat nur ergänzt, was ich verlangt habe. Im `git diff` sind es 11 neue Zeilen, und es gibt keine gelöschten oder geänderten Zeilen. Die neue Entscheidung „kein Zeitfenster mehr frei?“ steht direkt nach „Freie Zeitfenster anzeigen“ in der Wiederholung. Der Terminplaner bietet die Warteliste an, die Studentin entscheidet („Warteliste annehmen?“), und bei „ja“ setzt der Terminplaner sie auf die Warteliste. Danach endet der Ablauf im Endknoten. Die Bahnen sind richtig: anbieten und eintragen beim Terminplaner, die Frage bei der Studentin. Eine Annahme vom Agenten: Wenn die Studentin die Warteliste ablehnt, endet der Ablauf auch. Das habe ich nicht verlangt, und der Text sagt es nicht. Das ist also keine Vorgabe aus dem Text, sondern eine Entscheidung vom Agenten.

<!-- Schritt 7: Hat der Agent nur ergänzt, was verlangt war? Ist die neue
     Verzweigung richtig eingefügt? -->

## Aufgabe 3 — Klassendiagramm

<!-- Schritte 4 und 7: Zahl der Verstöße je Art, ohne und mit Ihren
     Regeln. -->

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | … | … |
| technische statt fachlicher Datentypen | … | … |
| Erfundenes (Attribute, Klassen, Operationen) | … | … |
| fehlende oder abweichende Multiplizitäten | … | … |
| Assoziation statt Komposition | … | … |

**Was die Regeln behoben haben und was nicht:** …

### Meine Regeln für Datenmodelle

<!-- Schritt 5: knapp und eindeutig, als Liste. Der Agent liest diesen
     Abschnitt in Schritt 6. -->

- …

## Aufgabe 4 — Zustandsdiagramm

<!-- Schritt 5: jede Abweichung, welche der Agent gemeldet hat, mit Ihrem
     Urteil (berechtigt / nicht berechtigt) und einem Satz Begründung. -->

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| … | … | … |

## Ein System, vier Sichten

<!-- Vor der nächsten Vorlesung. -->

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| … | … | … | … | … |

<!-- Je Zelle: unter welchem Namen und in welcher Form das Element dort
     vorkommt (Akteur, Use-Case, Aktion, Klasse, Zustand …), oder „—“. -->

### Wo passt es nicht zusammen?

- …

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** … in … Dateien