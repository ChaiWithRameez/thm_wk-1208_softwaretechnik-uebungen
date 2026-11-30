```mermaid
stateDiagram-v2
    state angeboten {
        frei --> gebucht : buchen
        gebucht --> frei : sortieren (bis 2 Std. vor Beginn)
        frei --> gesperrt : sperren
        gesperrt --> frei : freigeben
    }

    angeboten --> abgesagt : Sprechstunde absagen
    frei --> verfallen : Beginn erreicht
    gesperrt --> verfallen : Beginn erreicht
    gebucht --> wahrgenommen : Beginn erreicht
```