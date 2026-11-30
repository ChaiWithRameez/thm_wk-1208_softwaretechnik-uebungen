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

**Die Änderung um die Warteliste:** man sieht im 'git diff', dass der Agent die Ergänzung für den Fall ohne freies Zeitfenster  eingefügt hat, ohne den restlichen Ablauf umzustellen. Die neue Verzweigung sitzt an der passenden Stelle im Ablauf, und der Zweig über die Warteliste geht nach dem Setzen auf die Warteliste in einen eigenen Endknoten.

## Aufgabe 3 — Klassendiagramm

<!-- Schritte 4 und 7: Zahl der Verstöße je Art, ohne und mit Ihren
     Regeln. -->

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 0 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 3 | 1 |
| fehlende oder abweichende Multiplizitäten | 1 | 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** …

### Meine Regeln für Datenmodelle

- Nur fachliche Datentypen (z. B. `Datum`, `Uhrzeit`, `Text`, `Kennung`) verwenden, keine technischen Typen (wie `int`, `string`, `date`)
- Ausschließlich Klassen, Attribute, Operationen und Beziehungen aus der Beschreibung übernehmen; nichts hinzuerfinden (keine zusätzlichen Oberklassen oder Zusatzattribute)
- An jedem Ende jeder Beziehung explizite und exakt zum Text passende Multiplizitäten angeben

## Aufgabe 4 — Zustandsdiagramm

<!-- Schritt 5: jede Abweichung, welche der Agent gemeldet hat, mit Ihrem
     Urteil (berechtigt / nicht berechtigt) und einem Satz Begründung. -->

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Kein Startknoten für den gesamten Zustandsautomaten (nur `[*]` innerhalb von `state angeboten`) | nicht berechtigt | Der innere Initialknoten in `angeboten` legt den Einstieg fest, und in meiner Skizze ist kein äußerer Startknoten vorgesehen. |
| `abgesagt` ist nicht als Endzustand gekennzeichnet (`abgesagt --> [*]` fehlt) | nicht berechtigt | Da von `abgesagt` kein Übergang mehr wegführt, ist die Unveränderlichkeit des Zustands bereits ohne expliziten `[*]$-Endknoten da. |
| `wahrgenommen` ist nicht als Endzustand gekennzeichnet (`wahrgenommen --> [*]` fehlt) | nicht berechtigt | Ein Zustand ohne ausgehende Übergänge zeigt in der UML bereits an, dass keine weiteren Zustandswechsel mehr erfolgen. |
| `verfallen` ist nicht als Endzustand gekennzeichnet (`verfallen --> [*]` fehlt) | nicht berechtigt | Auch bei `verfallen` ist durch fehlende ausgehende Kanten schon abgebildet, dass sich der Zustand nicht mehr ändert. |

## Ein System, vier Sichten

<!-- Vor der nächsten Vorlesung. -->

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Zeitfenster | Use-Case / Ablauf | Aktion | Klasse `Zeitfenster` | Zustände (`frei`, `gebucht`, `gesperrt`, `abgesagt`, `wahrgenommen`, `verfallen`) |
| Lehrende | Lehrende | Lehrperson / Lehrende | Klasse `Lehrende` | — |
| Studierende | Studierende | Studierende | Klasse `Studierende` | — |
| Buchung | Use-Case (buchen / stornieren) | Aktion (buchen / stornieren) | Klasse `Buchung` | Zustand `gebucht` / Übergang `buchen` |
| Sprechstunde | Use-Case | Ablauf | Klasse `Sprechstunde` | Übergang `Sprechstunde absagen` |

### Wo passt es nicht zusammen?

- Im Klassendiagramm steht Zeitfenster als Klasse mit Assoziationen zu Sprechstunde und Buchung, während im Zustandsdiagramm die Zustände (frei, gebucht, gesperrt, abgesagt, wahrgenommen, verfallen) den Lebenszyklus zeigen, aber im Klassendiagramm kein eigener Ort für diese Zustände steckt
- Vorgänge wie buchen, sperren, freigeben oder Sprechstunde absagen sind im Zustandsdiagramm Übergänge, tauchen aber in den anderen Diagrammen nicht überall gleich als Use-Case oder Aktion auf
- Rollen wie Lehrende und Studierende kommen als Akteure und Klassen vor, hängen aber in den vier Sichten nicht immer mit denselben Begriffen und Abläufen zusammen

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** [Anzahl] in [Anzahl] Dateien