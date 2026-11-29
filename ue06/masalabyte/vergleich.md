# Von Hand und mit dem Agenten — Terminplaner für die THM

<!-- Aufgaben 1 bis 4 des Übungsblatts und „Vor der nächsten Vorlesung“.
     Ersetzen Sie jedes „…“ durch Ihre Angabe und fügen Sie so viele
     Zeilen hinzu, wie Sie benötigen. Löschen Sie die Kommentare, sobald
     Sie fertig sind. -->

## Aufgabe 1 — Use-Case-Diagramm

<!-- Schritt 5: Was hat der Agent anders gemacht als Sie? Achten Sie auf
     Erfundenes und Fehlendes, Use-Case oder Schritt, «include» und
     «extend», den Anmeldedienst. -->

- der Agent ergänzt zusätzliche Notizen/Hinweise (z. B. „für jede Buchung“, „eigene“) und zerlegt Abläufe in mehr Teil-Use-Cases als meine Zeichnung
- Das „extend“ für die Warteliste ist mit einer Bedingung versehen; bei den „include“-Beziehungen hat der Agent deutlich mehr „include“-Pfeile (vorallem Richtung Anmeldung) gesetzt als ich auf dem Papier.

**Meine Korrektur in `usecase.puml`:** 
- Ich habe den Use-Case „Zeitfenster in 15-Minuten-Blöcke unterteilen“ (`UC_Zeitfenster`) mit der zugehörigen `<<include>>`-Beziehung im PlantUML-Text entfernt, weil das Aufteilen in 15-Minuten-Fenster ein interner Schritt beim Anlegen einer Sprechstunde ist ist und keinen eigenen Use-Case darstellt.


## Aufgabe 2 — Aktivitätsdiagramm

<!-- Schritt 4: Was stimmte am Diagramm des Agenten nicht, und was haben
     Sie verbessert? -->

- nach „Zeitfenster noch frei? [nein]“ sind beim Rückweg die Aktionen „Zeitfenster auswählen“ und „Anliegen eintragen“ doppelt modelliert, der Rücksprung geht an `Zeitfenster noch frei?` statt an die Prüfung/Auswahl und es fehlt eine saubere Zusammenführung vom Rückweg.

**Die Änderung um die Warteliste:** …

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
