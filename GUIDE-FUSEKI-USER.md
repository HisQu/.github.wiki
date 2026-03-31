# Fuseki nutzen

*Letztes Update: 31. Februar 2026*

## Inhalt

1. [Wozu dieser Guide?](#wozu-dieser-guide)
2. [Grundprinzip](#grundprinzip)
3. [Zugriff und Voraussetzungen](#zugriff-und-voraussetzungen)
4. [So verwenden Sie den Dienst aktuell](#so-verwenden-sie-den-dienst-aktuell)
5. [Was Endnutzer aktuell mit dem Dienst tun können](#was-endnutzer-aktuell-mit-dem-dienst-tun-können)
6. [Was Endnutzer aktuell nicht tun sollten](#was-endnutzer-aktuell-nicht-tun-sollten)
7. [Typischer einfacher Nutzungsablauf](#typischer-einfacher-nutzungsablauf)
8. [Beispiel für eine sehr einfache Nutzung](#beispiel-für-eine-sehr-einfache-nutzung)
9. [Mögliche Fragen / Probleme](#Mögliche-Fragen)
11. [Aktuelle Nutzungssituation](#aktuelle-nutzungssituation)
12. [Aussicht](#Aussicht)

# Wozu dieser Guide?

> **Ziel:** Benutzer sollen mittels diesem Guide den Dienst im Browser öffnen, das Dataset `rg` auswählen und Abfragen ausführen können.


---

# Grundprinzip

Die Nutzung des Fuseki-Dienstes folgt einem einfachen Grundmuster:

1. **Browser statt lokaler Installation**  
   Der Zugriff erfolgt über eine Webadresse; zusätzliche lokale Software ist für Endnutzer nicht erforderlich.

2. **Lesender Zugriff auf bereitgestellte Daten**  
   Endnutzer sehen Daten ein und führen SPARQL-Abfragen aus, verändern aber nicht direkt die zugrunde liegende Ontologie.

3. **Technische Pflege bleibt getrennt**  
   Serverbetrieb, Container, Git-Workflows und Deployment sind Teil der technischen Dokumentation in `GUIDE_FUSEKI_RUNNING.md`.

---

# Zugriff und Voraussetzungen

Für die Nutzung benötigen Sie:

- einen Webbrowser
- die freigegebene Webadresse des Dienstes
- gegebenenfalls Zugangsdaten, falls der Dienst geschützt ist



Der Dienst ist über eine Webadresse erreichbar. Bis zur finalen Freischaltung sollte in der Dokumentation mit einem Platzhalter gearbeitet werden:

```text
https://<server-host>/fuseki-rg/
```

Sobald die endgültige öffentliche Adresse feststeht, soll hier die konkrete URL eingetragen werden.

---

# So verwenden Sie den Dienst aktuell

## 1. Webadresse im Browser öffnen

Öffnen Sie die bereitgestellte Adresse in Ihrem Browser, zum Beispiel:

```text
https://<server-host>/fuseki-rg/
```

Falls später eine endgültige Adresse freigegeben wird, verwenden Sie diese.

---

## 2. Falls nötig: anmelden

Je nach Freigabe kann es sein, dass Sie sich zuerst anmelden müssen.

Falls eine Anmeldung erforderlich ist:

- geben Sie Ihren Benutzernamen ein
- geben Sie Ihr Passwort ein
- bestätigen Sie die Anmeldung

Falls keine Anmeldung verlangt wird, können Sie direkt weitermachen.

---

## 3. Das Dataset auswählen

Nach dem Öffnen der Seite sehen Sie die Oberfläche von Fuseki.

Dort wählen Sie das Dataset:

```text
rg
```

Dieses Dataset enthält die für Sie bereitgestellten Daten.

---

## 4. Den Bereich für Abfragen öffnen

Suchen Sie auf der Oberfläche nach einem Bereich mit einer Bezeichnung wie:

- `query`
- `sparql`

Diesen Bereich öffnen Sie.

Dort können Sie eine Anfrage in das Eingabefeld schreiben oder eine bereits vorbereitete Anfrage einfügen.

---

## 5. Eine Anfrage eingeben

Wenn Sie nur prüfen möchten, ob der Dienst funktioniert, verwenden Sie am besten zuerst eine sehr einfache Testabfrage.

### Einfache Testabfrage

```sparql
ASK { ?s ?p ?o }
```

Diese Abfrage prüft nur, ob grundsätzlich Daten vorhanden sind.

### Erwartetes Ergebnis

Wenn alles korrekt funktioniert, erhalten Sie als Ergebnis:

```text
true
```

Das bedeutet: Der Dienst ist erreichbar und es sind Daten vorhanden.

---

## 6. Alternative Testabfrage

Wenn Sie statt eines einfachen Ja/Nein-Ergebnisses lieber eine Zahl sehen möchten, können Sie diese Abfrage verwenden:

```sparql
SELECT (COUNT(*) AS ?triples)
WHERE { ?s ?p ?o }
```

Diese Abfrage zählt die vorhandenen RDF-Tripel.

Das Ergebnis ist dann keine Wahr/Falsch-Antwort, sondern eine Anzahl.

---

# Was Endnutzer aktuell mit dem Dienst tun können

Aktuell ist die vorgesehene Nutzung vor allem:

- Daten ansehen
- Abfragen ausführen
- Ergebnisse prüfen
- Inhalte fachlich auswerten

Das System ist derzeit **nicht** als Bearbeitungsoberfläche für normale Anwender gedacht.

Das heißt insbesondere:

- Änderungen an der Ontologie nicht direkt im laufenden Fuseki-System vornehmen
- keine Serverbefehle ausführen
- keine technischen Wartungsschritte selbst durchführen

---

# Was Endnutzer aktuell nicht tun sollten
> [!Warning]
> Bitte **nicht direkt im laufenden System**:
>
> - Ontologie-Dateien bearbeiten
> - Datenstruktur eigenmächtig ändern
> - technische Einstellungen verändern
> - versuchen, Serverprobleme selbst zu beheben
>
> Wenn fachliche oder inhaltliche Änderungen notwendig sind, sollten diese über das zuständige Projektteam bzw. über das zugrunde liegende Repository eingespielt werden.

---

# Typischer einfacher Nutzungsablauf

Ein üblicher Ablauf für Endnutzer sieht so aus:

1. Webadresse öffnen!
2. Falls nötig anmelden
3. Dataset `rg` auswählen
4. Bereich `query` oder `sparql` öffnen
5. Anfrage einfügen
6. Anfrage ausführen
7. Ergebnis lesen und prüfen

---

# Beispiel für eine sehr einfache Nutzung

Wenn Sie nur testen möchten, ob der Dienst erreichbar ist:

1. Öffnen Sie die Seite
2. Wählen Sie `rg`
3. Öffnen Sie den Query-Bereich
4. Fügen Sie diese Abfrage ein:

```sparql
ASK { ?s ?p ?o }
```

5. Führen Sie die Abfrage aus
6. Prüfen Sie, ob als Ergebnis `true` erscheint

Wenn `true` erscheint, funktioniert der Zugriff grundsätzlich.

---

# Mögliche Fragen

<details>
<summary><strong>❓ Ich sehe die Seite, aber weiß nicht, was ich anklicken soll</strong></summary>

<br>

Suchen Sie nach einem Bereich mit der Bezeichnung:

- `query`
- `sparql`

Dort können Sie Ihre Anfrage eingeben.

</details>

<details>
<summary><strong>❓ Ich bekomme kein Ergebnis</strong></summary>

<br>

Bitte prüfen Sie:

- Ist die richtige URL geöffnet?
- Wurde das Dataset `rg` ausgewählt?
- Ist die Anfrage korrekt eingegeben?

Falls weiterhin Probleme auftreten, wenden Sie sich bitte an die technischen Ansprechpartner.

</details>




---

# Aktuelle Nutzungssituation

Nach aktuellem Stand gilt:

- der Dienst ist browserbasiert nutzbar
- das Dataset `rg` steht zur Verfügung
- einfache SPARQL-Abfragen können über die Weboberfläche ausgeführt werden
- die finale öffentliche Adresse kann sich noch ändern

Daher sollte in der Dokumentation bis zur endgültigen Freischaltung zunächst mit Platzhaltern gearbeitet werden.

---

# Aussicht

Langfristig sollte die Nutzung für Endanwender möglichst einfach, stabil und verständlich sein.

- feste, dauerhaft gültige Webadresse
- klar benannte Einstiegsseite
- einfache Browser-Nutzung ohne technische Hürden
- möglichst wenig Fach- oder Technikjargon in der Nutzerdokumentation
- klare Trennung zwischen Nutzung und technischer Pflege
- stabile öffentliche URL
- optional geschützter Zugriff mit Login
- vorbereitete Beispielabfragen für häufige Fragen
- kurze verständliche Hilfeseite direkt im Wiki
- Ansprechpartner für fachliche Rückfragen klar benannt
