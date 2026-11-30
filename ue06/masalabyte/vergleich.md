# Von Hand und mit dem Agenten — Terminplaner für die THM

## Aufgabe 1 — Use-Case-Diagramm

- der Agent ergänzt zusätzliche Notizen/Hinweise (z. B. „für jede Buchung“, „eigene“) und zerlegt Abläufe in mehr Teil-Use-Cases als meine Zeichnung
- Das „extend“ für die Warteliste ist mit einer Bedingung versehen; bei den „include“-Beziehungen hat der Agent deutlich mehr „include“-Pfeile (vorallem Richtung Anmeldung) gesetzt als ich auf dem Papier.

**Meine Korrektur in `usecase.puml`:** 
- Ich habe den Use-Case „Zeitfenster in 15-Minuten-Blöcke unterteilen“ („UC_Zeitfenster“) mit der zugehörigen „<<include>>“-Beziehung im PlantUML-Text entfernt, weil das Aufteilen in 15-Minuten-Fenster ein interner Schritt beim Anlegen einer Sprechstunde ist ist und keinen eigenen Use-Case darstellt.

## Aufgabe 2 — Aktivitätsdiagramm

- im ersten Entwurf des Agenten fehlte nach der Prüfung die Aktion „Buchung eintragen“ aus Beschreibung 2; diese habe ich vor der Gabelung ergänzt.
- bei einem bereits vergebenen Zeitfenster hatte der Agent eine überflüssige zweite Aktion Freie Zeitfenster erneut anzeigen eingebaut und die Schleife umständlich mit while und break gelöst. Stattdessen führt der nein-Zweig der Verzweigung jetzt über eine repeat-Schleife direkt zurück zur bestehenden Aktion „Freie Zeitfenster anzeigen“
- die Bedingung der Anmelde-Verzweigung „Bereits angemeldet?“ wurde an die Handzeichnung angepasst, sodass der nein-Zweig zu „Mit Hochschulkonto anmelden“ führt und beide Pfade danach wieder zusammengeführt werden
- die drei parallelen Aktionen nach dem Eintragen der Buchung sind über fork und end fork dargestellt

## Aufgabe 3 — Klassendiagramm

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 0 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 1 |
| fehlende oder abweichende Multiplizitäten | 0 | 2 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** Schon ohne Regeln gab es 0 Verstöße gegen die Regeln des Datenmodells; meine Regeln haben diesen fehlerfreien Stand im zweiten Durchlauf nur noch fest abgesichert. Auf meiner Skizze fehlt allerdings noch die Klasse „Sprechstunde“, und bei den Multiplizitäten stehen dort drei Punkte („0...1“, „1...“) statt zwei („0..1“, „1..*“).

### Meine Regeln für Datenmodelle

- Nur fachliche Datentypen (z. B. Datum, Uhrzeit, Text, Kennung) verwenden, keine technischen Typen (wie int, string, date)
- Klassen, Attribute und Beziehungen aus der Beschreibung übernehmen; nichts hinzuerfinden (keine zusätzlichen Oberklassen oder Zusatzattribute)
- An jedem Ende jeder Beziehung explizite und exakt zum Text passende Multiplizitäten angeben

## Aufgabe 4 — Zustandsdiagramm

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Kein Startknoten für den gesamten Zustandsautomaten (nur [*] innerhalb von state angeboten) | nicht berechtigt | Der innere Initialknoten in angeboten legt den Einstieg fest, und in meiner Skizze ist kein äußerer Startknoten vorgesehen. |
| abgesagt ist nicht als Endzustand gekennzeichnet ( abgesagt --> [*] fehlt) | nicht berechtigt | Da von abgesagt kein Übergang mehr wegführt, ist die Unveränderlichkeit des Zustands bereits ohne expliziten [*]$-Endknoten da. |
| wahrgenommen ist nicht als Endzustand gekennzeichnet (wahrgenommen --> [*] fehlt) | nicht berechtigt | Ein Zustand ohne ausgehende Übergänge zeigt in der UML bereits an, dass keine weiteren Zustandswechsel mehr erfolgen. |
| verfallen ist nicht als Endzustand gekennzeichnet ( verfallen --> [*] fehlt) | nicht berechtigt | Auch bei verfallen ist durch fehlende ausgehende Kanten schon abgebildet, dass sich der Zustand nicht mehr ändert. |

## Ein System, vier Sichten

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Zeitfenster | Use-Case / Ablauf | Aktion | Klasse Zeitfenster | Zustände (frei, gebucht, gesperrt, abgesagt) |
| Lehrende | Lehrende | Lehrende | Klasse Lehrende | — |
| Studierende | Studierende | Studierende | Klasse Studierende | — |
| Buchung | Use-Case (buchen / stornieren) | Aktion (buchen / stornieren) | Klasse Buchung | Zustand gebucht / Übergang buchen |
| Sprechstunde | Use-Case | Ablauf | Klasse Sprechstunde | Übergang Sprechstunde absagen |

### Wo passt es nicht zusammen?

- Im Klassendiagramm steht Zeitfenster als Klasse mit Assoziationen zu Sprechstunde und Buchung, während im Zustandsdiagramm die Zustände (frei, gebucht, gesperrt, abgesagt, wahrgenommen, verfallen) den Lebenszyklus zeigen, aber im Klassendiagramm kein eigener Ort für diese Zustände steckt
- Vorgänge wie buchen, sperren, freigeben oder Sprechstunde absagen sind im Zustandsdiagramm Übergänge, tauchen aber in den anderen Diagrammen nicht überall gleich als Use-Case oder Aktion auf
- Rollen wie Lehrende und Studierende kommen als Akteure und Klassen vor, hängen aber in den vier Sichten nicht immer mit denselben Begriffen und Abläufen zusammen

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** [19] in [7] Dateien