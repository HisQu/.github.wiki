# Git-Guide

*Letztes Update: 30. Januar 2026*

## Überblick

Dieses Dokument dient als Einstieg für **Git-Anfänger im Projekt HisQu**.  
Es erklärt Schritt für Schritt alle grundlegenden Arbeitsabläufe und Best Practices für den Umgang mit Git und GitHub im Projektkontext.

Der Guide behandelt folgende Themen:

1. [Repositorium in GitHub erstellen & lokal einrichten](#1-repositorium-in-github-erstellen--auf-dem-lokalen-gerät-einrichten)  
2. [Editable Installs & `pyproject.toml`](#2-editable-installs--pyprojecttoml)  
3. [Neue Features oder Bugfixes entwickeln](#3-neues-feature-oder-bugfix-entwickeln)  
4. [Merge Requests, Pull Requests, Issues & Commit Messages](#4-merge-requests-pull-requests-issues--commit-messages)  
5. [Branching-Strategie](#5-branching-strategie)  
6. [Contribution Guide (Contributing.md)](#6-contribution-guide)  
7. [Eine `.gitignore` Datei benutzen](#7-gitignore-benutzen)  
8. [Repositorium-Vorlagen](#8-template-repositories)  
9. [GitHub Actions (Grundlagen)](#9-github-actions-grundlagen)  
10. [Fehlerbehebung (Troubleshooting)](#10-fehlerbehebung-troubleshooting)  
11. [HisQu-spezifische Git-Themen (separater Guide)](#11-hisqu-spezifische-git-themen-separater-guide)

Wenn Sie bereits mit Git vertraut sind, empfiehlt es sich, direkt mit der [Branching-Strategie](#5-branching-strategie) zu beginnen.


---

## Maximen für alle mit `git` unerfahrenen Entwickler

+ Halten Sie Ihr Repositorium **sauber**. Dazu gehört eine gute Projektstruktur, aber auch das Überdenken, welche Dateien und Ordner auf das Repositorium committet werden. Kompilierte Dateien etwa, werden nicht mit hochgeladen.
+ Verwenden Sie sogenannte **sprechende Commit-Struktur** ([siehe Abschnitt 4](#4-merge-requests-pull-requests-issues--commit-messages)), damit einerseits die Repositoriumsgeschichte nachvollziehbarer ist, andererseits etwa Ihr Commit als Nachricht zu einem dazugehörigen Issue referenziert wird.
+ Jedes Projekt braucht eine **README.md**, die das Aufsetzen und die Nutzung durch den Benutzer instruiert.
+ Niemals **API-Schlüssel oder Passwörter** committen → Hierzu `.env` verwenden!
+ **Committe oft, aber logisch:** kleine, abgeschlossene Änderungen sind besser nachvollziehbar.

---

## **1. Repositorium in GitHub erstellen & auf dem lokalen Gerät einrichten**

### 1.1 Neues Repositorium erstellen

> **Ziel** ist es hier, online auf der Plattform Github ein Repositorium, also sozusagen ein neues Projekt zu erstellen. Nach der Anleitung 1.1 ist das Repositorium nun online gespeichert.

Öffnen Sie die [GitHub-Neues-Repositorium-Webseite](https://github.com/new), um ein neues Repositorium zu erstellen.
``Achtung:`` Damit die zu HisQu gehörigen Repositorien möglichst einheitlich und standardisiert sind, sollten beim Erstellen das [offizielle HisQu-Template-Repository](https://github.com/HisQu/template-repository) als Vorlage benutzt werden.
![image](https://github.com/HisQu/.github/raw/main/media/newRepo.png)
![image](https://github.com/HisQu/.github/raw/main/media/newRepo2.png)
![image](https://github.com/HisQu/.github/raw/main/media/newRepo3.png)

Schaue dir für eine Schritt-für-Schritt-Anleitung dazu diesen [Videoausschnitt](https://youtu.be/cu0wDSdVGt0?t=364) an.

### 1.2 Repositorium klonen

> Damit auf ihrem lokalen Gerät an dem Repositorium weiterentwickelt werden kann, müssen Sie sich zuerst eine Kopie auf ihren Rechner speichern.

**Variante: ohne git-Befehle**
Öffnen Sie das Repositorium und klicken Sie auf ``Code``. Wenn Sie sich nur einmalig den Code ziehen möchten, können sich den Code als ``.zip`` herunterladen.
Wenn Sie allerdings an dem Projekt partizipieren möchten, Code nicht nur ausführen, sondern auch Änderungen teilen möchten, sollten Sie sich ``Git`` auf ihrem PC installieren.

**Variante: mit git-Befehle**

Installieren Sie, falls nicht schon geschehen, ``Git`` auf ihrem lokalen Gerät. Öffnen Sie dazu das Terminal und führen Folgendes aus auf ...

... **Windows:**

```bash
winget install --id Git.Git -e --source winget
```

...**Linux (Ubuntu):**[^1]

```bash
sudo apt update
sudo apt install git -y
```

...**MacOS:**

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install git
```

Sobald Sie Git auf ihrem Rechner installiert haben, führen Sie Folgendes in dem Terminal aus (wobei Sie repository-url durch die URL des zu klonenden Repositoriums ersetzen und projektverzeichnis durch den Namen des für das geklonte Repositorium erzeugten Ordners):

**Für alle Betriebssysteme:**

```bash
git clone <repository-url>
cd <projektverzeichnis>
```

> *Kopiert das Projekt auf deinen lokalen Rechner und wechselt in den Projektordner.*

---

## **2. Editable Installs & `pyproject.toml`**

> Im HisQu-Umfeld nutzen wir **keine Submodules** mehr, sondern **editable installs** (PEP 660). Damit bleiben Abhängigkeiten im lokalen Workspace editierbar, und Änderungen wirken sofort.

### 2.1 Kurz erklärt

- Die zentrale Datei ist `pyproject.toml` (Abhängigkeiten, Metadaten, Build-Setup).
- Für die Entwicklung installierst du das Projekt im Editable-Mode.

```bash
pip install -e .
# mit dev-Abhängigkeiten:
pip install -e ".[dev]"
```

> *So bleibt der Code direkt bearbeitbar, ohne nach jeder Änderung neu zu installieren.*

**Referenzen:**  
- [TEMPLATE-Reposiries](https://github.com/HisQu/template-repository) 
- [GUIDE-Best-Coding-Practices](https://github.com/HisQu/.github/wiki/GUIDE-Best-Coding-Practices#Pythonprojekt-Standards) – siehe PEP 660

---

## **3. Neues Feature oder Bugfix entwickeln**

> **Features und Bugfixes** ermöglichen es, **neue Funktionen** zu entwickeln oder bestehende Fehler gezielt zu beheben, ohne den Hauptcode zu beeinträchtigen. Durch **eigene Branches** bleiben Änderungen klar getrennt, nachvollziehbar und können kontrolliert in den Hauptzweig integriert werden.

### 3.1 Feature-Branch erstellen

Ein Feature ist eine neue Funktion oder Erweiterung im Code. Dafür legst du einen eigenen Branch an, z. B. ``feature/login-system``.

```bash
git checkout main     # oder dev
git pull origin main  # oder dev
git checkout -b feature/<feature-name>
```

> *Erstellt einen neuen Branch für dein Feature, basierend auf dem aktuellen Entwicklungsstand.*
Warum `main` oder `dev`? Siehe [Branching-Strategie](#5-branching-strategie).

### 3.2 Änderungen committen & pushen

Haben Sie eine Lösung gefunden, die das Projekt voran bringt, sollten Sie diese neue Version in das Repositorium "hochladen".

```bash
git add .
git commit -m "feat: <beschreibung>"
git push -u origin feature/<feature-name>
```

> *`git add .` staged alle Änderungen – außer Dateien aus der `.gitignore` (siehe [Abschnitt 7](#7-gitignore-benutzen)). `commit` speichert sie lokal, `push` lädt sie auf GitHub hoch.*

### 3.3 Bugfix-Branch erstellen

Ein Bugfix dient dazu, **bestehende Fehler** oder unerwartetes Verhalten im Code zu beheben, ohne neue Funktionen hinzuzufügen. Dafür wird ein eigener Branch erstellt, z. B. ``bugfix/fix-login-error``.

```bash
git checkout main     # oder dev
git pull origin main  # oder dev
git checkout -b bugfix/<bug-name>
```

> *Erstellt einen neuen Branch zur gezielten Fehlerbehebung auf Basis des aktuellen Entwicklungsstands.*
Warum `main` oder `dev`? Siehe [Branching-Strategie](#5-branching-strategie).

Nachdem der Fehler behoben wurde, können die Änderungen wie gewohnt committet und gepusht werden:

```bash
git add .
git commit -m "fix: <kurze Fehlerbeschreibung>"
git push -u origin bugfix/<bug-name>
```

> *`git add .` staged alle Änderungen – außer Dateien aus der `.gitignore` (siehe [Abschnitt 7](#7-gitignore-benutzen)). So bleibt jede Korrektur sauber dokumentiert und kann über einen Pull Request in den Hauptzweig integriert werden.*

---

## **4. Merge Requests (Pull Requests), Issues & Commit Messages**

### 4.1 Merge Request

> Ein Merge Request dient dazu, Änderungen aus einem Branch kontrolliert in den Hauptzweig zu integrieren. Dadurch können andere Teammitglieder den Code prüfen, Feedback geben und Konflikte vermeiden.

```bash
# Branch pushen
git push -u origin feature/<feature-name>
```

> *Lädt deinen Branch auf GitHub hoch, sodass daraus ein Merge Request erstellt werden kann.*
> Auf der GitHub-Webseite wird daraus automatisch in dem Repositorium ein Pull-Request vorgeschlagen.

### 4.2 Pull Request

Vorgehen auf der GitHub-Webseite:

1. Branch pushen
2. GitHub → Compare & pull request
3. Beschreibung hinzufügen
4. Reviewer auswählen, Review abwarten und bei konstruktivem Review den Code anpassen. Dann starte wieder beim Branch-Push.

> Ein Pull Request ermöglicht sauberes Team-Review und hält den Code stabil.

### 4.3 Issues

> Ein Issue dient als zentrale Stelle, um Aufgaben, Fehler, Ideen oder Verbesserungsvorschläge festzuhalten. Es hilft dabei, den Entwicklungsprozess übersichtlich zu gestalten und Diskussionen zu einzelnen Themen zu bündeln. Entwickler können Issues nutzen, um Probleme zu melden, neue Features vorzuschlagen oder Fortschritte zu dokumentieren.

**Vorgehen:**

1. GitHub → Issues → New Issue
2. Problem oder Feature klar beschreiben
3. Screenshots oder Beispiele hinzufügen

**Optional** kannst du beim Commit oder Pull Request auf ein Issue verweisen:

```
git commit -m "fix: corrected login bug (Closes #12)"
```

> *Damit wird das Issue automatisch geschlossen, sobald der Pull Request gemergt wird.*

Alternativ können Sie ein **Issue referenzieren**, um eine Verbindung zwischen deinem Commit oder Pull Request und einem bestehenden Issue herzustellen:

```
related to #13241
```

Damit wird das entsprechende Issue automatisch **verlinkt** und eine **Nachricht im Issue** selbst hinterlassen.
So sehen alle Beteiligten sofort, dass dein Commit oder Pull Request im Zusammenhang mit diesem Issue steht, ohne es dabei zu schließen.
Das sorgt für bessere Nachvollziehbarkeit und hält den Projektkontext transparent.

### Commit Messages

> Commit Messages dokumentieren welche Änderung vorgenommen wurde und warum. Sie sollten kurz, prägnant und im Imperativ formuliert sein.

```
  git commit -m "feat: add user login feature"
```

  **Beispiel:**

```
  feat: add support for user login
  Closes #17
```

> *„feat“ signalisiert ein neues Feature, „fix“ eine Fehlerbehebung usw.*

---

## **5. Branching-Strategie**

> Branches lassen sich gut wie die Äste eines Baumes vorstellen: Der Hauptzweig (``main``) bildet den stabilen Stamm, von dem sich kleinere Entwicklungsäste (``dev``, ``feature/...``, ``fix/...``) abzweigen. Jeder Branch steht für einen bestimmten Zweck. Diese Struktur hilft dabei, Änderungen sauber zu trennen, parallel zu entwickeln und jederzeit einen stabilen Hauptcode beizubehalten.

| Branch-Typ      | Zweck                       | Basis    | Beispiel            |
| --------------- | --------------------------- | -------- | ------------------- |
| `main`        | Stabiler Release-Branch     | —       | —                  |
| `dev`         | Aktueller Entwicklungsstand | main     | dev                 |
| `feature/...` | Neue Funktionen             | dev      | feature/data-import |
| `fix/...`     | Fehlerbehebungen            | dev/main | fix/auth-error      |

**Workflow:**
`feature` → Pull Request → `dev` → Merge → (Tests) → Merge nach `main` für Release.

> *Wenn Sie an einem neuen Feature oder Bugfix arbeiten, beginnen Sie in einem eigenen Branch, wie etwa ``feature/...`` oder ``fix/....`` Dort können Sie Änderungen entwickeln und testen, ohne den aktuellen Entwicklungsstand anderer zu beeinflussen. Sobald Ihre Arbeit abgeschlossen und erfolgreich getestet ist, erstellen Sie einen Pull Request in den dev-Branch. In diesem Branch werden alle laufenden Entwicklungen zusammengeführt und überprüft. Nach erfolgreichem Review und bestandenen Tests wird Ihr Code in dev gemergt. Wenn der Entwicklungsstand stabil und freigegeben ist, erfolgt anschließend der Merge von dev nach main – dieser Branch stellt den offiziellen Release-Stand dar.*

---

## **6. Contribution Guide**

**Code of Conduct**

> Der Contribution Guide (``Contributing.md``) beschreibt, wie Sie aktiv zum Projekt beitragen können (durch neue Features, Bugfixes oder Verbesserungen). Er dient als Orientierung, um eine einheitliche Arbeitsweise sicherzustellen und die Zusammenarbeit im Team effizient zu gestalten. Durch klar definierte Schritte und Standards wird gewährleistet, dass alle Beiträge nachvollziehbar, testbar und konsistent mit dem bestehenden Code umgesetzt werden.

### 6.1 Wie beitragen

- **Bugs:** Issue mit reproduzierbaren Schritten erstellen.
- **Features:** Vorab im Issue diskutieren.
- **Pull Requests:**
  - Fork erstellen
  - Branch anlegen
  - Standards einhalten ([Coding Practices](../README.md))
  - PR mit sinnvoller Beschreibung einreichen

### 6.2 Entwicklungsumgebung

1. [Virtuelle Umgebung]()<!-- set referenz later when theres a specific entry at the wikie->
2. [Dependencies installieren]()<!-- set referenz later when theres a specific entry at the wikie->
3. [`.env` einrichten]()<!-- set referenz later when theres a specific entry at the wikie->

### 6.3 Commit-Konventionen

```
feat: add new API endpoint
fix: correct bug in auth middleware
docs: update README
test: add unit tests for parser
```

---

## **7. .gitignore benutzen**

> Die Datei ``.gitignore`` legt fest, welche Dateien Git nicht versionieren soll. Sie verhindert, dass unnötige oder sensible Daten in das Repository gelangen – etwa kompilierte Dateien, temporäre Logs oder private Konfigurationsdaten. Gerade bei sensiblen Informationen wie API-Schlüsseln oder Zugangsdaten in einer .env-Datei ist Vorsicht geboten: Werden solche Dateien versehentlich hochgeladen, können sie über Commit-Hashes oder den Git-Verlauf rekonstruiert und missbräuchlich verwendet werden. Ebenso schützen Sie Ihr Repository davor, mit großen oder automatisch generierten Dateien (z. B. aus Build- oder Cache-Verzeichnissen) „zugemüllt“ zu werden, die keinen Mehrwert für die Versionskontrolle haben.

### Beispiel

```bash
.env
__pycache__/
.vscode/
dist/
build/
*.log
```

### Beste Praxis

- `.gitignore` **immer** gleich beim Start des Projekts anlegen.
- Vor jedem Commit prüfen: `git status` zeigt dir, was ignoriert oder getrackt wird.
- Bei Änderungen: `.gitignore` aktualisieren und committen.

---

## **8. Template Repositories**

> Ein Template Repository dient als vorgefertigte Projektvorlage, die eine konsistente Struktur und bewährte Standards für neue Repositories bereitstellt. Dadurch sparen Sie Zeit beim Setup, vermeiden wiederkehrende Fehler und stellen sicher, dass alle Projekte auf derselben technischen Basis aufbauen. Templates enthalten häufig bereits eine sinnvolle Ordnerstruktur, eine passende .gitignore, vorkonfigurierte Linter- und CI-Workflows sowie Vorlagen für Dateien wie ``README``, ``LICENSE`` oder ``.env``. So müssen Sie nicht bei jedem neuen Projekt bei null beginnen, sondern können direkt mit der eigentlichen Entwicklung starten – einheitlich, effizient und fehlerresistent.

### 8.1 Verwendung

1. Template auswählen → „Use this template“
2. Neues Repository erstellen
3. Projekt anpassen (README, `.env`, Pipelines)

### 8.2 Best Practices

- Immer das **offizielle HisQu-Template** verwenden.
- Nach Erstellung prüfen:
  - `.gitignore` enthält projektspezifische Regeln
  - `LICENSE`, `README`, `CONTRIBUTING` angepasst
  - GitHub Actions richtig konfiguriert

---

## **9. GitHub Actions (Grundlagen)**

1.  **Verzeichnis:** Workflows sind YAML-Dateien im Verzeichnis `.github/workflows/` deines Repositories.
2.  **Struktur einer Workflow-Datei (`*.yml`):** Ein einfacher Workflow könnte so aussehen:

    ```yaml
    name: Beispiel Workflow
    on: [push] # Auslöser, z.B. bei jedem Push
    jobs:
      build:
        runs-on: ubuntu-latest
        steps:
          - name: Code auschecken
            uses: actions/checkout@v4
          - name: Hallo Welt ausgeben
            run: echo "Hallo Welt!"
    ```

    * `name:` Der Name des Workflows.
    * `on:` Das Ereignis (Trigger).
    * `jobs:` Enthält einen oder mehrere Jobs.
    * `jobs.<job_id>.runs-on:` Definiert den Runner (Betriebssystem).
    * `jobs.<job_id>.steps:` Liste von Schritten.
        * `uses:` Nutzt fertige Marketplace Actions.
        * `run:` Führt Shell-Befehle aus.

### 9.2 Initialer Sync im NEUEN Repository (Labels)

Nachdem ein *neues* Repo aus dem Template erstellt wurde, müssen die Labels *einmalig manuell* synchronisiert werden:

1.  Gehe zum **neu erstellten** Repository.
2.  Gehe zum Tab "Actions".
3.  Wähle den Workflow "Sync Labels from Template (Script)" (oder ähnlich benannt). Dieser Workflow wurde aus dem Template mitkopiert.
4.  Klicke auf "Run workflow".
5.  Gib bei `template_repo` den Namen des Template-Repositories ein: `HisQu/template-repository`.
6.  Klicke auf "Run workflow".
    * *Dieser Workflow nutzt das Standard `GITHUB_TOKEN` des neuen Repos und benötigt keine spezielle Konfiguration.*

### 9.3 Sync zu BESTEHENDEN Repositories (Labels & Issue Templates)

Um Labels und Issue Templates auf *bereits existierende* Repositories anzuwenden oder diese nachträglich zu aktualisieren:

1.  **Workflow:** Nutze den Workflow `Sync Settings to Existing Repos`. **WICHTIG:** Dieser Workflow wird **im Template-Repository** (`HisQu/template-repository`) ausgeführt, nicht in den Ziel-Repos!
2.  **Trigger:** Gehe zum Actions-Tab des **Template-Repositories** (`HisQu/template-repository`), wähle den Workflow "Sync Settings to Existing Repos" aus und klicke auf "Run workflow".
3.  **Inputs:**
    * `target_repos`: Gib eine **komma-separierte Liste** der Ziel-Repos an (Format: `HisQu/repo1,HisQu/repo2`).
    * `template_repo`: Sollte standardmäßig `HisQu/template-repository` sein.
    * `prune_labels`: `true`, um Labels in Ziel-Repos zu löschen, die nicht im Template sind. Standard: `false`.
    * `force_update_issue_templates`: `true`, um existierende Issue Templates im Ziel-Repo zu überschreiben. Standard: `false`.
4.  **Benötigt PAT:** Dieser Workflow braucht ein **Personal Access Token (PAT)** mit erweiterten Rechten, da er von *einem* Repo auf *viele andere* zugreift.

### 9.4 Personal Access Token (PAT) für Sync erstellen

Das `Sync Settings to Existing Repos`-Workflow benötigt ein Token mit Rechten für das Template-Repo und alle Ziel-Repos.

**Empfehlung: Fine-grained PAT erstellen:**

1.  **Ort:** Persönliche GitHub Settings > Developer settings > Personal access tokens > Fine-grained tokens.
2.  **Details:** Klicke "Generate new token", gib Name (z.B. `HisQu Repo Sync Token`) & Ablaufdatum (z.B. 90 Tage) an.
3.  **Resource owner:** Wähle die Organisation **`HisQu`** aus.
4.  **Repository access:** Wähle "Only select repositories" -> Füge Template-Repo (`HisQu/template-repository`) + **alle relevanten Ziel-Repos** hinzu. (Muss bei neuen Ziel-Repos ggf. erweitert werden!)
5.  **Permissions:** Repository permissions -> `Contents: Read & write`, `Issues: Read & write`.
6.  **Generieren & Kopieren:** Token generieren und **sofort kopieren**.
7.  **Genehmigung (WICHTIG):** Ein `HisQu` **Org Owner muss das Token genehmigen** (Org Settings > Personal access tokens > Pending requests).
8.  **Als Secret speichern:** Genehmigtes Token als **Organization Secret** (z.B. `ORG_SYNC_PAT`) speichern (Org Settings > Security > Secrets and variables > Actions) und dem Template-Repo Zugriff darauf geben.

**Sicherheitshinweis:** Erstelle Tokens immer mit den minimal nötigen Rechten. Das Token läuft ab (z.B. 90 Tage) und muss dann neu erstellt/aktualisiert werden.

### 9.5 Wichtige Konzepte (Kurz)

* **Secrets:** Sicheres Speichern von sensiblen Daten (wie PATs) über `secrets.SECRET_NAME` im Workflow.
* **Permissions:** Der `permissions:` Block in Workflows definiert die Rechte des Standard `GITHUB_TOKEN`.
* **Marketplace Actions:** Fertige Actions (`uses: org/repo@version`) für Standardaufgaben nutzen (z.B. `actions/checkout`, `actions/github-script`).

---

## **10. Fehlerbehebung (Troubleshooting)**

**Warum überhaupt zurücksetzen?**

> Manchmal verschlimmbessert man etwas: ein fehlerhafter Merge, ein missglücktes Refactoring, versehentlich eingecheckte Dateien/Secrets oder ein Experiment, das den Build zerlegt. In solchen Fällen hilft es, den Branch auf einen bekannten guten Zustand zurückzusetzen oder einzelne frühere Commits gezielt wiederherzustellen. Ziel: schnell wieder arbeits- und releasefähig werden – ohne langfristig Chaos zu hinterlassen.

**Die drei Operationen:**

- ``git reset`` schreibt die lokale Historie um (gefährlich bei geteilten Branches).
- ``git revert`` erstellt einen neuen Commit, der Änderungen rückgängig macht (historienfreundlich).
- ``git reflog`` zeigt dir, wo HEAD zuletzt war.

**Wann sollte man was nutzen?**

- **Kleiner Fehler** im geteilten Branch (main/dev) → ``git revert``
- **Lokaler Feature-Branch** verschlimmbessert und noch nicht geteilt → ``git reset --hard <good-hash>``
- Remote ist korrekt, **lokale Kopie kaputt** → ``git reset --hard origin/<branch>``
- **Nur einzelne Dateien defekt** → ``git restore --source=<hash> -- <file>``
- **Panik** → ``git reflog ansehen``

### 10.1 Branch auf Remote-Zustand zurücksetzen

Hierbei wird der Fortschritt im Branch verworfen und auf den Remotestand zurückgesetzt.

```
git fetch origin
git reset --hard origin/<branch>
```

> *Setzt den lokalen ``<branch>`` exakt auf den Zustand von ``origin/<branch>`` zurück.*

### 10.2 Vorherigen Commit ansehen

```
git checkout <commit-hash>
# oder moderner:
# git switch --detach <commit-hash>

# zurück zum Arbeitsbranch:
git checkout <branch>
# oder: git switch <branch>
```

> *Ermöglicht eine read-only-Sicht auf einen alten Stand, um zu prüfen, ob das der „gute“ Zustand ist.*

### 10.3 Branch hart auf alten Commit zurücksetzen

1. Backup-Branch anlegen

```
git branch backup/<branch>-pre-reset

```

2. Hard Reset durchführen:

```
git reset --hard <commit-hash>
git push --force origin <branch>   # nur nach Absprache in Team-Branches!
```

> *Setzt den Branch auf ``<commit-hash>`` zurück. Mit ``--force`` überschreibst du den Remote-Verlauf. Dies sollte mit dem Team zuvor abgesprochen werden.*

### 10.4 Änderungen rückgängig machen, ohne Historie umzuschreiben

```
git revert <commit-hash>
# mehrere:
git revert <hash1> <hash2> <hash3>
```

> *Erzeugt einen neuen Commit, der die Änderungen rückgängig macht. Sicher für ``main/dev``.*

### 10.5 Einzelne Dateien aus früherem Commit wiederherstellen

```
# Datei wie in <commit-hash> wiederherstellen:
git checkout <commit-hash> -- path/to/file

# alternativ:
git restore --source=<commit-hash> -- path/to/file

git commit -m "revert(file): restore path/to/file from <commit-hash>"
```

> *Praktisch, wenn nur 1–2 Dateien „kaputt“ sind, nicht der ganze Branch.*

### 10.6 Alle verschlimmbessert? Dann ein Rollback zu einem früheren Hash

```
git reflog
# gewünschten früheren HEAD wählen und zurückspringen:
git reset --hard <reflog-hash>
```

---

## **11. HisQu-spezifische Git-Themen (separater Guide)**

HisQu-spezifische Git-Themen sind in einem eigenen Guide beschrieben:  
[HisQu-Spezifischer-GitGuide](GUIDE-GitHisQuSpecific)

---
<br /><br />
[Zurück zur Wiki-Startseite](https://github.com/HisQu/.github/wiki)<br />
[Zurück zur HisQu-Landing-Page](https://github.com/HisQu)<br />
[zur HisQu-Webseite](https://www.hisqu.de/)<br />


[^1]: Der Befehl kann sich je nach **Distribution** unterscheiden. Nachfolgend die Git-Installationsbefehle für die gängisten Distributionen: 
       **Ubuntu / Debian / Linux Mint:** sudo apt install git -y
       **Fedora:** sudo dnf install git -y
       **Arch/ Manjaro:** sudo pacman -S git
       **openSUSE:** sudo zypper install git
