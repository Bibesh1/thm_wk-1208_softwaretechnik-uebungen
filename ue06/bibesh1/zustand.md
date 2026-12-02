```mermaid
stateDiagram-v2
    [*] --> angeboten

    state angeboten {
        [*] --> frei
        frei --> gebucht : buchen
        gebucht --> frei : stornieren [bis 2h vor Beginn]
        frei --> gesperrt : sperren
        gesperrt --> frei : freigeben
    }

    angeboten --> abgesagt : Sprechstunde absagen
    gebucht --> wahrgenommen : Beginn erreicht
    frei --> verfallen : Beginn erreicht
    gesperrt --> verfallen : Beginn erreicht

    abgesagt --> [*]
    wahrgenommen --> [*]
    verfallen --> [*]
```