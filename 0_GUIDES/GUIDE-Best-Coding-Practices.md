
## Inhalt

<!-- toc -->
1. [Planung vs. Prototyping](#planung-vs-prototyping)
2. [Code-Stil](#code-stil)
3. [Dokumentation](#dokumentation)
   1. [Wie dokumentiert man die Spezifikation?](#wie-dokumentiert-man-die-spezifikation)
   2. [Wie dokumentiert man die Implementierung?](#wie-dokumentiert-man-die-implementierung)
4. [Softwareprojekt Standards](#softwareprojekt-standards)
   1. [Pythonprojekt Standards](#pythonprojekt-standards)
5. [Empfohlene Tools](#empfohlene-tools)
   1. [Code-Formatierung und Linting-Werkzeuge](#code-formatierung-und-linting-werkzeuge)
   2. [CLI Tools](#cli-tools)
6. [`git` Repositories](#git-repositories)

<!-- tocstop -->
<!-- /toc -->



<br>

# Planung vs. Prototyping
Manchmal tendiert man dazu schnell zu programmieren und währenddessen zu
überlegen. Ein Problem entsteht jedoch wenn man etwas am Anfang hätte
bedenken müssen, es aber vegaß. Die Lösung meist: Umschreiben des Codes.
Oder noch schlimmer: Ignorieren. Da eine **Spezifikation** für
wissenschaftliches Programmieren nun ohnehin notwendig ist, schadet es
nicht sie vor der Implementation (wenigstens informell) zu schreiben.

Auf der anderen Seite, gehört **Refactoring** zum Programmieren dazu. Gerade
bei neuen Technologien und unscharfen Anforderungen, ist es oft besser
schnell etwas zum Laufen zu bringen, um dann zu evaluieren, ob die Idee
funktioniert.

---

> **Grundsätzlich:** Plane so viel, dass du ***klare Ziele*** hast – aber akzeptiere, dass sich Hypothesen ändern und **Refactoring** (=Umschreiben) dazugehört.

---

**Drei verbreitete Arbeitsstile:**  
| Arbeitsstil | Geeignet, wenn … | Risiko | Erfolgsfaktoren |
|------|------------------|---------|-----------------|
| **1. Voraus planen & selten refaktorieren** | • Stack und Domäne sind vertraut<br>• Anforderungen sind stabil | Pläne überleben selten den ersten Kontakt mit der Realität! | • Domain-Knowledge<br>• Architektur-Skizzen |
| **2. Schnell prototypen & regelmäßig refaktorieren** | • Neue Technologien<br>• Unscharfe Anforderungen | Refactoring-Aufwand wird unterschätzt! | • Enge Zusammenarbeit mit LLM: *"Here are 100 lines of ugly code. Make it beautiful!"* <br> • Kleine Commits<br>• Automatisierte Tests<br> |
| **3. "Vibe-Coding"** | • Hoher Zeitdruck<br>• Viel Boilerplate | Man ist den Grenzen des LLMs ausgeliefert! | • Am besten ganz vermeiden! <br>• Kopiere keinen code, den du nicht verstehst! |




> **Praxis-Tipp:**  Kombiniere 1 und 2. Skizziere Modul-Grenzen vorab,
> implementiere klein. Sobald du ~100 Zeilen funktionierenden Code hast,
> lass es eine LLM refactoren, und prüfe, ob der neue Code noch
> funktioniert. Schließlich frage dich, wie sich dein Modul in die
> bestehende Architektur einfügt. Gibt es uberlappende Funktionanitäten? 
> Könnte eine Funktion von anderen Modulen wiederverwendet werden?



<br>





<!--- ------------------------------------------------------------- -->
<!--- ------------------------------------------------------------- -->
<!--- ------------------------------------------------------------- -->

# Code-Stil

**Was ist überhaupt *"Schöner"* Code ..?!**  
> *Stell dir vor, du hast schlecht geschlafen und überhaupt keine Lust
zu arbeiten. Nun musst du einen Bug in deinem Code beheben, den du **vor 6 Monaten** das letzte mal gesehen hast. Wenn du <u>länger
als 1 Minute</u> brauchst, um **deine eigene Funktion** zu verstehen, ist der Code
**nicht "schön"**.*





**Beispiele:**
  
- <details>
  <summary><u>Method-chaining innerhalb einer Zeile</u></summary>
    
  ```python
  # UGLY:
  DF = pd.read_csv("data.csv").dropna().drop_duplicates().sort_values(by="column").head(10)

  # BETTER - Operations are clear and commentable:
  DF = (
      pd.read_csv("data.csv")
      .dropna()          # Comment 1
      .drop_duplicates() # Comment 2
      .sort_values(by="column")
      .head(10)
  )
  ```

  </details>


- <details>
  <summary><u>Verschachtelung</u></summary>

  ```python
  # UGLY:
  def transform(nums: list[int]) -> list[int]:
      result = []
      for n in nums:                 # Schleife 1
          if n % 2 == 0:             # if-Ebene 1
              if n > 0:              # if-Ebene 2
                  result.append(n)
              else:
                  result.append(-n)
          else:
              if n < 0:              # if-Ebene 2
                  result.append(abs(n))
              else:
                  result.append(0)
      return result
      
      
  # BETTER - Separate Logic from Looping:

  def transform(nums: list[int]) -> list[int]:
      """Entry-Point: genau 1 Schleife."""
      return [_map_value(n) for n in nums]

  def _map_value(n: int) -> int:
      """Genau 1 If/Else – entscheidet „gerade & positiv“ vs. Rest."""
      if n % 2 == 0 and n > 0:
          return n
      return abs(n)
  ```

  </details>

<br>

**DRY — Don't Repeat Yourself**  
- Code-Wiederholungen sind problematisch, weil ein Bug für jede Wiederholung
korrigiert werden müsste. 
- DRY ist jedoch kein Dogma.
- **Beispiele:**

  - <details>
      <summary><u>Small Helper Functions (JS)</u></summary>

    ```javascript
    // UGLY:
    // two endpoints, same email regex duplicated
    if (!/^[\w.-]+@\w+\.\w{2,}$/.test(req.body.email)) { … }
    …
    if (!/^[\w.-]+@\w+\.\w{2,}$/.test(profile.email)) { … }

    // Better:
    const isEmail = e => /^[\w.-]+@\w+\.\w{2,}$/.test(e);

    if (!isEmail(req.body.email)) { … }
    …
    if (!isEmail(profile.email)) { … }
    ```
  </details>

  - <details>
    <summary><u>Decorator (Python)</u></summary>

    ```python
    # === UGLY: =====================================

    def clean_data(df: pd.DataFrame) -> pd.DataFrame:
        start = time.perf_counter()               # repeated !!!
        df = df.dropna().reset_index(drop=True)   # placeholder workload
        print(f"[timing] clean_data took {time.perf_counter() - start:.3f}s")  # repeated
        return df

    def train_model(df: pd.DataFrame):
        start = time.perf_counter()               # repeated !!!
        # … heavy ML training happens here …
        print(f"[timing] train_model took {time.perf_counter() - start:.3f}s")  # repeated
        return "model-obj"


    # === BETTER: ===================================

    from functools import wraps

    def timed(fn):
        """Generic wrapper: one place, one truth."""
        @wraps(fn)
        def wrapper(*args, **kwargs):
            start = time.perf_counter()
            result = fn(*args, **kwargs)
            print(f"[timing] {fn.__name__} took {time.perf_counter() - start:.3f}s")
            return result
        return wrapper

    @timed
    def clean_data(df: pd.DataFrame) -> pd.DataFrame:
        return df.dropna().reset_index(drop=True)

    @timed
    def train_model(df: pd.DataFrame):
        # … heavy ML training …
        return "model-obj"
    ```

    </details>

- **Typische Ausnahmen für DRY:**  
  - Lesbarkeit & Flexibilität: Kleine Duplikate vermeiden unnötige (Datei-)Sprünge im Code und ermöglichen funktionsspezifische Anpassungen. Es ist also ok, ähnliche Helfer-Funktionen in verschiedenen Skripten zu duplizieren.
  - „Rule of Three“: Erst ab der dritten Wiederholung abstrahieren. Kein over-engineering!
  - Einmal-Skripte/Migrationen: Kurze Lebensdauer rechtfertigt Copy-&-Paste.
  - Konfiguration/Konstanten: Getrennte Kopien für unabhängige Services.
  - Prototyping: Erst refactoren, wenn das Experiment bleibt.




<!--- ------------------------------------------------------------- -->
<!--- ------------------------------------------------------------- -->
<!--- ------------------------------------------------------------- -->

<br>

# Dokumentation


> ***Dokumentation** = Erklärung davon _Was_ (*Spezifizierung*) und _Wie_ (*Implementierung*)ein Programm etwas tut?



**Grundsätzlich:**  
1. **!!! Code muss *auch ohne Kommentare* selbsterklärend sein:** Intuitive Benennung & einleuchtende Struktur.
2. Nutze Kommentare, Docstrings, README.md, etc. ausschließlich um die **Spezifikation** und **komplexe Implementation** zu erklären.



<details>
  <summary><u>Negativbeispiel: Nutzlose Kommentare (Rust)</u></summary>

    Es stellt sich für einen Entwickler ohne Kenntnis der Codebase die Frage: Was macht die Funktion? Warum ruft der Teil den ich umschreiben soll sie auf? Was ist ein JSON Parse Tree? Sind die Nodes in der ersten Zeile nodes meines Parsetrees? 

  ```rust
  // === UGLY: ====================================
  #[tauri::command]
  fn get_json_parse_tree(id: usize, store: State<ParseInfoStore>) -> Result<serde_json::Value, String> {
      let nodes = store.nodes.lock().unwrap();
      let parse_info = nodes.get(&id).ok_or("Invalid parse info id")?;
      
      Python::with_gil(|py| {
          // Get the `get_json` attribute from the Python object.
          let get_json_method = parse_info.getattr(py, "get_json").map_err(|e| e.to_string())?;
          // Call the method with no arguments.
          let json_py = get_json_method.call0(py).map_err(|e| e.to_string())?;
          // Extract the returned string.
          let json_str: String = json_py.extract(py).map_err(|e| e.to_string())?;
          // Parse the JSON string into a serde_json::Value.
          serde_json::from_str(&json_str).map_err(|e| e.to_string())
      })
  }


  // === Better: ====================================

  /// Gets a JSON representation of the current (meaning partial) ParseTree from a ParseInformation instance
  #[tauri::command]
  fn get_json_parse_tree(id: usize, store: State<ParseInfoStore>) -> Result<serde_json::Value, String> {
  ```
  </details>



## Wie dokumentiert man die Spezifikation?

- **README.md**
  * Beschreibt **was** das Projekt tut und **warum**, nicht die interne Implementierung.
  * Enthält: Zweck und Zielgruppe, Grober Architekturüberblick, I/O-Verträge, Nebenwirkungen, Externe Abhängigkeiten, Installation & Nutzung, CLI-Kommandos, Einschränkungen.

- **Modul-Docstring**
  - In der ersten Zeile der Moduldatei (`modul.py`).
  - Kurzer Überblick zum **Modulzweck** und zu Schnittstellen. 
  - Sichtbar via `print(modul.__doc__)`.
  - Enthält: Ziel/Zweck, wichtige Inputs/Outputs, Nebenwirkungen, externe Services.
  - <details>
    <summary><u>Beispiel (Python)</u></summary>

    ```python
    """modul.py
    Konvertiert Roh-JSON zu normalisierten CSVs.
    Input: ./data/*.json
    Output: ./out/*.csv
    Side-Effects: schreibt in ./cache · Abhängigkeiten: Redis.
    """
    ```
    
    </details>

- **Funktions-/Klassen-Docstrings**
  - Beschreiben **was** eine Einheit tut, nicht den Algorithmus.
  - Stil: Sphinx- oder Google-Style; Typannotationen ergänzen die Spezifikation.
  - Inhalt: Kurzbeschreibung, Parameter, Rückgabewert, Exceptions; ggf. Beispiele.
  - <details>
    <summary><u>Beispiel (Sphinx)</u></summary>

    ```python
    from pathlib import Path
    from json import JSONDecodeError

    def load_json_from_path(path: Path) -> dict:
        """Lädt JSON von Pfad und gibt Dict zurück.

        :param path: Existierender JSON-Pfad
        :return: Geparstes Objekt
        :raises FileNotFoundError: Wenn Datei fehlt
        :raises JSONDecodeError: Bei invalider Syntax
        """
    ```



## Wie dokumentiert man die Implementierung?

- **Sinnvolle Benennung**
  - Macht Code **selbsterklärend**.
  - Deskriptiv, aber knapp; keine kryptischen Abkürzungen ohne Grund.
  - Namen spiegeln Domäne und Datentyp.
  - Beispiel:
    ```python
    def load_json_from_path(path: Path) -> dict: ...
    # statt
    def ldj(p): ...
    ```

- **Kommentare (Block/obendrüber)**
  - Erklären **Wie** und **Warum** bei nicht offensichtlicher Logik oder Struktur.
  - Direkt über dem Block platzieren.
  - Kurz und präzise: Kontext, Invarianten, Performance-Tradeoffs.
  - Beispiel:
    ```python
    # Prevents double-counting cached entries
    for key in seen_keys:
        ...
    ```

- **Inline-Kommentare**
  - Für dichte, fehleranfällige Einzeiler.
  - Nur wenn der Zweck nicht sofort klar ist; knapp halten.
  - Beispiel:
    ```python
    m *= beta1  # Apply bias correction (Adam step)
    ```







<br>









<!--- ------------------------------------------------------------- -->
<!--- ------------------------------------------------------------- -->
<!--- ------------------------------------------------------------- -->

<br>

# Softwareprojekt Standards



> ***Projekt** = ein strukturiertes Set von Dateien und Verzeichnissen, das den Quellcode, die Abhängigkeiten, die Konfiguration und die Dokumentation für eine Softwareanwendung enthält. <br>

<br>



> **Grundsätzliche Ziele:**
> 1. Komfortable Wartung
> 2. Zuverlässige Installation
> 3. Qualitätskontrolle (tests)
> 4. Sicherer Umgang mit sensiblen Daten (`.env`)
> 5. Zusammenarbeit (Standards)



**Wozu?**  
- Professionalität: *Einhalten der 'best practices' gehört zum guten Ton*.
- Korrekte Anwendung des Python-Ökosystems (pip, PyPI, etc.).
- Unterstützung essentieller Entwickler-Standards  (packaging, CI/CD).
- Unterstützung beliebter Tools (`uv`).
- Zusammenarbeit innerhalb & außerhalb des Teams: *Code wird nutzbar für alle Entwickler weltweit*.

<!--- ------------------------------------------------------------- --->

<br><br>

## Pythonprojekt Standards

**PEP & PyPA-Standards:**  
>***PEP** = Python Enhancement Proposal: Standards, die von der
Python Community beschlossen wurden. <br>
>***PyPA** = Python Packaging Authority: Gruppe, die sich um
Packaging-Standards kümmert.



<!-- Zentrale Links -->
[PEP 8]: https://peps.python.org/pep-0008/
[PEP 405]: https://peps.python.org/pep-0405/  
[PEP 621]: https://peps.python.org/pep-0621/  
[PEP 660]: https://peps.python.org/pep-0660/  
[PEP 751]: https://peps.python.org/pep-0751/  
[PyPA: src-Layout]: https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/ 

[PEP 508]: https://peps.python.org/pep-0508/


| Standard | Kerninhalt | Wozu? | Ersetzt |
|:----------------------|:---------------------------|:-------------------------------|:------------------|
| [PEP 405] | `venv` | Ein `venv` pro Projekt entkoppelt Abhängigkeiten voneinander und vom Betriebssystem. | `virtualenv`, globale Installation  |
| [PEP 621] | `./pyproject.toml` | Zentrale Datei für Abhängigkeiten & Metadaten (build-tools, dependencies, etc.) | `setup.py`, `requirements.txt`, `quick_setup.py` |
| [PEP 660] | Editable install | Direkte Bearbeitung des Quellcodes ohne Neuinstallation mit Vorteilen der Installation | `setup.py develop` |
| [PEP 751] | `./pylock.toml` | Lock-File für platformunabhängige & deterministische Abhängigkeitsverwaltung | `requirements.txt` als Lockdatei |
| [PyPA: src-Layout] | `./src/mein_modul` | Ordnerstruktur mit bester Kompatibilität zu `pyproject.toml`, `pytest` und templates | flaches Layout |


<!--- ------------------------------------------------------------ --->
<br><br>

**[PEP 405]: Virtuelle Umgebungen (`venv`)**

A virtual environment (venv) is a directory on your computer containing
a python executable and python libraries. It is created using a *global*
python installation (on your operating system) of one specific version.
Each project should have its own venv to avoid dependency conflicts.
Installing packages outside a venv is bad practice, as it pollutes the
global python environment.

```bash
# Create a .venv directory containing the venv
python -m venv .venv  
# Activate the virtual environment:
source .venv/bin/activate  # on macOS/Linux
.venv\Scripts\activate     # on Windows CMD (Powershell)
# Double check which python is used:
which python               # should point to .venv/bin/python
```

```bash
# Create a .venv using uv
uv venv --seed  # --seed includes pip, setuptools, wheel
# Activate as usual:
source .venv/bin/activate  # on macOS/Linux
```



<br><br>
<!--- ------------------------------------------------------------ --->



**[PEP 621]: `pyproject.toml`**

Moderne Python-Projekte bevorzugen `pyproject.toml` als zentrale
Konfigurationsdatei. Sie unterstützt enorm viele Features, benötigt aber
verglichen zu einer `setup.py` oder `requirements.txt`  kaum Mehraufwand.

- Sie macht jedes Python-Projekt zu einem installierbaren Paket (löst `setup.py` ab).  
 → Dadurch lässt sich eine GitHub-URL als Abhängigkeit in einer anderen pyproject.toml oder requirements.txt nutzen, anstelle der üblichen über PyPI-Paketnamen.
- Auflistung der Abhängigkeiten (löst `requirements.txt` ab).
  - Unterstützt Git-Repositories mit branch, commit oder tag ([PEP 508]), sofern diese installierbar sind.
- Auflistung optionaler Abhängigkeits-Gruppen (z. B. dev, test, docs).
  - Erspart dem end-Nutzer unnötige Paket-Installationen und verhindert Konflikte zwischen Entwicklungs- und Produktions-Abhängigkeiten.
- Verknüpfung von CLI-Kommandos mit Funktionen (entry points).
- Unterstützung beliebter Tools (z. B. `uv`, `hatchling`).
- Was wird installiert? 
  - `setuptools` sammelt standardmäßig alle Module (`.py`) und Pakete (`__init__.py`) in Projekt-Root.
  - Falls Unterverzeichnis  (z.B.: `./src/mein_projekt`) genutzt wird, musst du `packages = ["mein_projekt"]` angeben.

<details>
<summary><u>Beispiel</u></summary>

```toml
# === BENÖTIGTE SEKTIONEN ============================

[build-system]  
requires = ["setuptools", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "mein_projekt"
version = "0.1.0"
description = "Eine kurze Beschreibung meines Projekts"
authors = [
    { name = "Max Mustermann", email = "max@mustermann.com" }
]
dependencies = [
    # Aus pypi.org:
    "numpy",             
    "pandas>=1.3.5",     # Minimale Version fixieren
    "requests==2.26.0",  # Exakte Version fixieren
    "flask",             # Ohne version wird diese automatisch bestimmt
    # Aus github.com:
    "myrepo @ git+https://github.com/HisQu/myrepo.git",
    "myrepo2 @ git+https://github.com/HisQu/myrepo2.git@main",  # branch 
    
    # ... füge mehr im Laufe des Projektes hinzu ...
]

# === OPTIONALE SEKTIONEN: ============================

[dependency-groups]
# Gruppen von Abhängigkeiten (z.B. dev, test, docs)
dev = [  # $ pip install -e mein_projekt[dev]
    "pytest>=7.1.2",
    "black",
    "mypy",
]

# Benötigt, falls du ein src-layout nutzt
[tool.setuptools]
package-dir = { "" = "src"}
[tool.setuptools.packages.find]
where = ["src"]                    # < Scan only src/ for packages

[tool.x]
# Konfiguration für Drittanbieter-Tools (z.B. uv, black, mypy)
...
```
</details>



Jedes python Projekt mit einer `pyproject.toml` kann wie folgt installiert werden:

```shell
# Von github.com:
git clone https://github.com/benutzer/mein_projekt.git
pip install -e ./mein_projekt  # Editable install (PEP 660)

# Installation optionaler Abhängigkeits-Gruppen:
pip install -e ./mein_projekt[dev]  # Installiert dev-Abhängigkeiten

# Nach Veröffentlichung auf pypi.org:
pip install mein_projekt
```

<br><br>
<!--- ------------------------------------------------------------ --->

**[PEP 660]: Editable Install**

Bei einer Installation mit `pip install -e .` (Editable Mode)
bleibt der Quellcode im Projektverzeichnis, statt in `.venv/lib/site-packages`
kopiert zu werden. Änderungen am Code werden sofort wirksam. Du musst
nicht nach jeder Änderung neu installieren (sofern keine kompilierten Dateien betroffen sind).


```shell
git clone https://github.com/benutzer/mein_projekt.git
cd mein_projekt
pip install -e .  # Editable: Dateien bleiben im Projektordner.
pip install .     # Normale Installation: Dateien werden in .venv/lib/site-packages kopiert
```




<br><br>
<!--- ------------------------------------------------------------ --->

**[PEP 751]: Lock-Dateien**

Lock-Dateien sind Momentaufnahmen aller installierten Pakete mit *exakten Versionen und Quellen*.  
- **Vorteile:**
  - Schnellere Installation da keine erneute Versionsauflösung nötig.
  - Deterministische Installation (z. B. in CI/CD).
  - Klare Updates: Änderungen an Abhängigkeiten sind sofort sichtbar.   
    - Passiver Schutz vor ungewollten Updates mit code-brechenden Änderungen (z. B. API-Änderungen).
    - Diff zeigt genau, was sich geändert hat.
  - Anfügen von Hashes zur Integritätsprüfung (Schutz gegen supply-Chain Angriffe).
  - Umgang mit platformspezifischen Abhängigkeiten (z. B. Windows-only, MacOS-only), *aber keine absolute Garantie für Cross-Platform!*
- **Nachteile:**
  - Zusätzlicher Wartungsaufwand durch Aktualisierung der Lock-File (kann automatisiert werden, z. B. mit `just`, `make`)
  - Anfällig für Fehler in Abhängigkeitsketten (Einfach lösbar durch Versionsfixierung in `pyproject.toml`)
  - Evtl. neuer Lock nötig beim Wechsel der Platform.

**Formate:**  
[PEP 751] definiert das Standardformat `pylock.toml`. 
Da das Format noch jung ist, existieren verschiedene (ältere) Lock-Formate:

[`pip-tools`]: https://github.com/jazzband/pip-tools
[`uv`]: https://astral.sh/uv
[`pipenv`]: https://pipenv.pypa.io/en/latest/

| Lockfile |  Tool | Bedeutung | Empfehlung | Cross-Platform Unterstützung |
|:---|:---|:---|:---|:---|
| `pylock.toml` | `pip` (>=25.1) | offizielles, tool-agnostisches Lock-Format | **Empfohlen** | Unterstützt Multi-Use, OS-Marker  |
| `uv.lock` | [`uv`] | eigenes Lockformat von [`uv`], inspiriert von [PEP 751] | **Empfohlen** | Enthält Marker für OS, Architektur, Python-Version; strebt universellen Lock an |
| `requirements.txt` | [`pip-tools`] | verbreitet, aber unstandardisiert | **Veraltet**  | Sehr eingeschränkt: Marker ausgewertet zur Erstellungszeit, nicht in Lock selbst |
| `requirements-dev.txt` | [`pip-tools`] | Enthält zusätzliche Entwicklungsabhängigkeiten | **Veraltet**  | Eingeschränkt wie `requirements.txt` |
| `Pipfile.lock` | [`pipenv`] | Lockformat pipenv | **Veraltet** | Hat andere Mechanismen, nicht [PEP 751] |



**Wann aktualisieren / erzeugen?**  
- Bei Änderungen an Abhängigkeiten (hinzufügen, entfernen, upgraden)  
- Beim Setup neuer Umgebungen (CI, neuer Entwickler)  
- Bei Einführung oder Erweiterung auf neue Platformen (Windows, MacOS, Linux)

**Bei Konflikten 💥**  
- Lock-Dateien dürfen temporär ignoriert werden: Installation mit `pip install -e .` benötigt nur `pyproject.toml` und löst die Abhängigkeits-Versionen jedes mal von neuem. 
- Problematische Abhängigkeit identifizieren und version in `pyproject.toml` fixieren.


<br><br>
<!--- ------------------------------------------------------------ --->


**[PyPA: src-Layout]**

```bash
# src layout (empfohlen)           # flaches Layout (riskant)
myproject/                          myproject/
├── src/                            │
│   └── myproject/                  │
│       ├── __init__.py             │
│       ├── main.py                 ├── main.py
│       └── package/                ├── package/
│           ├── __init__.py         │   ├── __init__.py
│           └── module.py           │   └── module.py
├── tests/                          ├── tests/
│   └── test_module.py              │   └── test_module.py
├── README.md                       ├── README.md
└── pyproject.toml                  └── pyproject.toml
```

- **Vorteile des `src/`-Verzeichnis:**  
  - Verhindert versehentliche Importe aus dem Arbeitsverzeichnis via `PYTHONPATH`  
    → Tests und Laufzeit sind gezwungen, die installierte Version zu verwenden, nicht das Quellenverzeichnis. Das deckt Import-Probleme auf, die beim flachem Layout verborgen blieben. 
  - Saubere Builds / Wheels: nur das Paket unter `src/` kommt in die Distribution, andere Dateien (Skripte, Tests) bleiben außen (gut für Docker). 
  - Besseres Zusammenspiel mit modernen Tools (z. B. ``pytest``, ``hatch``, [`uv`], `tox`, `ruff`), die src-Layouts automatisch erkennen.
  - Einheitliche Konfiguration in `pyproject.toml`, unabhängig von der internen Struktur unter `src/`:  
    → Tools müssen nur wissen, dass der importierbare Code unter `src/` liegt, und nicht, wie viele Ebenen darunter.

[`sys.path`]: https://www.geeksforgeeks.org/python/sys-path-in-python/

- **Warum zusätzlich `src/myprojekt/` als Paketordner?**  
  - *Das ist 100% Absicht*: `./myprojekt/src/myprojekt`
  - Ohne den Unterordner `myprojekt/` lägen alle Pakete direkt unter `src/` auf [`sys.path`] und es gäbe keinen gemeinsamen Namespace `myprojekt`.
  - Saubere Trennung von Repository und Python-Namespace:
    - Der äußerste Ordner benennt das *Repository* (wird von der Installation nicht verwendet).
    - Der innere Ordner benennt das *Python-Paket*, das sich mit `import mein_projekt` importieren lassen wird.
  - Das Ermöglicht absolute Import-Pfade, z.b.: `from myprojekt.package import module`:
    - Andernfalls müssen *relative Imports* oder *Bare-Imports* benutzt werden, diese sind ungeeignet:
    - ***Relative Imports*** sind imports mit `.` (`from .package import module`). Sie funktionieren nur, wenn das Modul als Teil eines Pakets ausgeführt wird (z. B. `python -m myprojekt.package.module`). Wird es stattdessen direkt aus `src/` als Skript gestartet, endet das in `ImportError: attempted relative import with no known parent package`. Damit wird lokales Arbeiten an isolierten Modulen `python src/...py` fehleranfällig, und man ist faktisch an paketbasierte Entry-Points (`python -m ...`) gebunden.
    - ***Bare-Imports*** sind Imports, die so tun, als wäre der aktuelle Ordner schon auf oberster Ebene. `import module` funktioniert dann nur zur runtime, und auch nur weil `module` zufällig auf [`sys.path`] liegt, weil im selben aktuellen Ordner. Statische tools wie Pylance sehen aber keinen runtime-Kontext und erwarten den vollen Pfad `myprojekt.package.module`; damit ist statische Analyse innerhalb `myprojekt` falsch, weil `module` kein Top-Level-Modul ist. Ohne verlässliche statische Code-Analyse (Refactoring, Jump-to-definition, Auto-Import) sollte nicht entwickelt werden.
  - Das ermöglicht Erweiterung auf *Monorepo*: Unterstützung mehrerer *unabhängiger* Pakete im selben Repo (``src/pkg_a``, ``src/pkg_b``, ... ).
    - *ABER:* Die meisten Standard-Setups gehen von *genau einem* Hauptpaket unter `src/` aus. Mehrere unabhängige Pakete unter `src/` sind möglich, erfordern aber explizite Konfiguration im `pyproject.toml` (Custom package discovery).


- **Nachteile:**  
  - Geringer Mehraufwand beim Setup (Installationsschritt, Konfiguration von `package_dir = {"": "src"}` etc.).
  - Nicht direktes Ausführen aus dem Quellverzeichnis (du kannst z. B. kein `python mein_projekt/main.py` in der Root machen).
  - Für Anfänger gewöhnungsbedürftig, da die doppelte Ordnerstruktur zuerst unnötig wirkt.


<br>



<!--- ------------------------------------------------------------- -->
<!--- ------------------------------------------------------------- -->
<!--- ------------------------------------------------------------- -->
<br>


# Empfohlene Tools

Das sind nicht unbedingt Standards, aber sehr zu empfehlen, weil sie,
Platform-unabhängig (shell, powershel), robust und beliebt in der
Community sind und tatsächlich den Workflow zu vereinfachen und nicht
komplizierter machen.

<br>

## Code-Formatierung und Linting-Werkzeuge

Wir automatisieren die Einhaltung von Style Guides und die Suche nach grundlegenden Fehlern (Linting) mit Werkzeugen.

- **black:** Automatischer Code-Formatter, [PEP 8]-kompatibel.  
  ([vscode addon](https://github.com/microsoft/vscode-black-formatter))

<!---  
- **.editorconfig:** Zur automatischen Formatierung in Editoren wie VS Code. Eine `.editorconfig`-Datei im Projektwurzelverzeichnis stellt sicher, dass z.B. Einrückungen und Zeilenenden projektweit konsistent sind. Die meisten modernen Editoren unterstützen dies nativ oder per Plugin. [Weitere Infos und Beispiele](https://github.com/editorconfig/editorconfig/wiki/Projects-Using-EditorConfig).
- **Pycodestyle (für Python):** Prüft die [PEP 8]-Konformität. Installation: `pip install pycodestyle`. Nutzung z.B. via `pycodestyle dein-script.py`.
--->

- **Pre-Commit Hooks:** Führt automatische Checks (z.B. mit Pycodestyle) vor jedem Commit aus. Installation: `pip install pre-commit`. Konfiguration erfolgt in `.pre-commit-config.yaml`. Einmalige Installation im Repo: `pre-commit install`.


<!--- ------------------------------------------------------------ --->
<br>

## CLI Tools

[`direnv`]: https://github.com/direnv/direnv
[`just`]: https://github.com/casey/just

| Tool | Funktion / Kernidee | Nutzen im Projekt-Workflow |
|:----|:----------------------|:-----------------------------|
| [`uv`] | Extrem schneller Paket- und Projektmanager für Python; Ersatz für ``pip``, ``pipx``, ``pip-tools``, ``virtualenv``, etc. | Installationen, Abhängigkeiten, Lockfiles & virtuelle Umgebungen mit einem Tool verwalten |
| [`direnv`] | Automatisches Laden / Entladen von Umgebungsvariablen pro Verzeichnis via `.envrc` | Projekt-spezifische Umgebungen sauber halten, .env unauffällig integrieren |
| [`just`] | Kommando­runner (Make-ähnlich), definiert wiederkehrende Tasks in `justfile`  | Einheitliche, dokumentierte Befehle (z. B. `just test`, `just lint`) für Entwickler & CI |

<br><br>
<!--- ------------------------------------------------------------ --->

**[`uv`] — Eine Revolution für Python Paket-Management..?**

Bei jeder Installation einer Abhängigkeitsliste (egal ob
`requirements.txt` oder `pyproject.toml`) muss zunächst die korrekte
Version jeder Abhängigkeit aufgelöst werden. `pip` braucht dafür unter
linux ca. 30 Sekunden, unter Windows sogar mehrere Minuten. Das macht
das Lösen von Fehlern in der Abhängigkeitskette extrem zeitaufwändig und
frustrierend. `uv` ist das erste (und bisher einzige) Tool, das dieses
Problem löst. Es übernahm die python-community im Sturm (69.5k stars auf
github innerhalb 20 Monaten) und eliminiert das bisherige Chaos an
Python-Tools, weil es `pip`, `pipx`, `pip-tools`, `virtualenv`
vollständig ersetzt.

- **Vorteile:**
  - Extrem schnell (in *Rust* geschrieben)
  - Löst auch die Python-Version auf (z. B. `python>=3.10`)
    - Es liest die python-version aus der `pyproject.toml` (oder `python.version`)  
    → Keine zig global installierten python-Versionen.  
    → Keine manuelle Auswahl der richtigen python-Versionen für das venv.
  - Erstellt automatisch ein venv z.B. bei `uv run module.py`
  - Ein globaler cache für alle venvs. Normalerweise cached pip Pakete pro venv, das spart enorm viel speicher.
  - Unterstützt Backend-Auswahl (CPU, CUDA, ROCm etc) über Index-Quellen + Marker:
    <details> <summary><u>Beispiel: PyTorch-Backend in pyproject.toml </u></summary>

    ```toml
    # Installiert CUDA-Backend auf allem, außer CPU-Backend auf MacOS
    [tool.uv.sources]
    torch = [
      { index = "pytorch-cu118", marker = "sys_platform != 'darwin'" },
      { index = "pytorch-cpu", marker = "sys_platform == 'darwin'" }
    ]
    
    [[tool.uv.index]]
    name = "pytorch-cu118"
    url = "https://download.pytorch.org/whl/cu118"
    explicit = true
    
    [[tool.uv.index]]
    name = "pytorch-cpu"
    url = "https://download.pytorch.org/whl/cpu"
    explicit = true
    ```

    </details>

- **Nachteile**
  - Relativ neu (scheint aber robust zu sein)
  - Umstellung (geht schnell, bekannte `pip` syntax)


<br><br>
<!--- ------------------------------------------------------------ --->

**[`direnv`] — Automatische Umgebungsvariablen pro Verzeichnis**

`direnv` ist eine plattformübergreifende CLI-Erweiterung (shell, Powershell), das beim Wechsel in ein Verzeichnis automatisch Umgebungsvariablen lädt und beim Verlassen wieder entfernt. Es ist ideal, um projekt-spezifische Umgebungen zu verwalten (z. B. API-Keys, Datenbank-URLs, Pfade etc.), funktioniert nahtlos mit `.env`-Dateien, und lässt sich mit einem `.envrc`- script erweitern.

  <details>
  <summary><u>Beispiele für .envrc</u></summary>
  
  ```bash
  # Grundlegende Einstellungen
  PATH_add ~/.local/bin           # Zu $PATH hinzufügen
  dotenv_if_exists .env           # Nur laden, wenn vorhanden
  export PROJECT_ROOT=$PWD        # $PWD ist immer dort, wo .envrc liegt
  export OTHER_SETTING=foo        # Weitere nützliche Umgebungsvariablen

  # venv automatisch erstellen & aktivieren (mit direnv)
  layout python 3.11              # venv erstellen und aktivieren (in .direnv/python-3.11)
  ```

  ```bash
  # venv automatisch erstellen & aktivieren (mit uv)
  export UV_PROJECT_ENVIRONMENT="./.venv"  # Wo soll die venv liegen?
  uv sync --frozen                         # venv erstellen & lock prüfen
  source "$UV_PROJECT_ENVIRONMENT/bin/activate"  # venv aktivieren
  ```
  </details>
  
* **Vorteile:**  
  - Einfache Installation
  - Komfortabler Wechsel zwischen venvs, Umgebungen, Konfigurationen, etc.
  -  [`direnv`] unterstützt `.env`-Dateien via Funktionen wie `dotenv` oder `dotenv_if_exists`, sodass sensible Variablen getrennt gehalten werden und `.envrc` lediglich referenziert statt sie direkt zu enthalten. 
  - `.envrc` ist ein Shell-Skript und kann beliebige Logik enthalten.  
  - Sicherheit: Eine neue oder geänderte `.envrc` wird **nicht automatisch ausgeführt**. Erst nach deiner Freigabe via `direnv allow`
* **Wichtige Sicherheitsfallen 🔒**  
  - Blindes erlauben (`direnv allow`) einer `.envrc` ermöglicht prinzipiell alles (Shell-Besitz, Dateimanipulation etc.). Es ist also **kritisch**, vor dem Freigeben jede `.envrc` zu prüfen, besonders bei gemeinschaftlich genutzten Repos. 
  - Wird eine `.envrc`-Datei in einem übergeordneten Verzeichnis geändert, kann das unter Umständen automatisch in untergeordneten Pfaden übernommen werden (ohne neues `allow`).


<br><br>
<!--- ------------------------------------------------------------ --->


**[`just`] — Wiederkehrende Tasks dokumentiert und einheitlich ausführen**

`just` ist ein plattformübergreifender Kommando-Runner (in *Rust*
geschrieben) für Routine-Aufgaben wie Builds, Tests, oder
Lockfiles. Tasks werden in einer `justfile` (im Projekt-Root) als kleine Funktionen
(*"Recipes"*) definiert und dokumentiert.

<details>
  <summary><u>Beispiele justfile</u></summary>
  
```makefile
# GENERELLE SYNTAX:

# Docstring for the recipe (optional)
recipe-name *ARGS:
    echo "Hello, World!"
    echo "This is a recipe."
    rm {{ARGS}}     # Pass arguments
alias rcp-nm:=recipe-name  # Create an alias for the recipe  
```

```makefile
# RECIPES TO BUILD & RUN FRONT- & BACKEND:
build:
    pip install -e .                  # Backend (Python)
    npm run build --prefix frontend   # Frontend bauen

run:
    uvicorn backend.app:app --reload &    # Backend starten
    npm run dev --prefix frontend         # Frontend starten

# RECIPE TO CREATE LOCK-FILES:
# Creates uv.lock based on pyproject.toml and exports pylock.toml.
lock *ARGS:
    just _check-uv
    uv lock {{ARGS}}
    uv export -o pylock.toml --quiet

# PICK YOUR FAVORITE LANGUAGE:
# Use current python interpreter (venv)
python-recipe:
    #!/usr/bin/env python3
    import sys
    print(sys.executable)
    print('Hello from python!')
```
</details>


- **Vorteile:**
  - **Einheitliche Workflows:** Alle führen dieselben Befehle aus  reproduzierbar, dokumentiert und versioniert.  
  - **Team-„Gedächtnis“:** Bewährte Workflows bleiben erhalten, auch wenn Teammitglieder wechseln.  
  - **Lernerleichterung:** Neue Mitglieder verstehen Abläufe schneller, da `just --list` automatisch alle Aufgaben beschreibt.  
  - **Fehlervermeidung:** Flags oder Pfade werden nicht mehr vergessen; Rezepte laufen immer gleich.  
  - **Cross-Tool Integration:** Kombiniert Python-, Node-, Docker- oder CI-Kommandos unter einer gemeinsamen Syntax.  
    - Freie Auswahl des Interpreters für Rezept, z.B. `#!/usr/bin/env python3` zeigt auf das derzeit aktive Python (venv).
  - **Trivial zu debuggen:** Rezepte sind einfache Shell-Kommandos.  
  - **CI-kompatibel:** Einmal definiert, identisch nutzbar lokal wie in der Pipeline.

- **Nachteile:**
  - Keine Nennenswerten: Wer `just` nicht benutzen will, muss es nicht tun, die Einzel-Befehle bleiben bestehen.





<!--- ------------------------------------------------------------- -->
<!--- ------------------------------------------------------------- -->
<!--- ------------------------------------------------------------- -->
<br>

<!---
Das hier ist mir zu viel Text, wenig Aussage: Keiner ht Zeit, das alles zu lesen. Stichpunkte!
--->

<!---
Ein sauber strukturiertes Repository ist die Grundlage für einen effizienten Workflow und den sicheren Umgang mit Projektressourcen. Die folgenden Abschnitte zeigen, wie durch klare Projektstrukturen und den verantwortungsvollen Umgang mit sensiblen Daten eine zuverlässige Arbeitsbasis geschaffen wird.
--->


# `git` Repositories



---

> **Grundsätzliche Ziele:**
> 1. Versionskontrolle
> 2. CI/CD - Pipeline (Qualitätskontrolle)
> 3. Sicherer Umgang mit sensiblen Daten (`.env`)
> 4. Zusammenarbeit (Feature-Branches, Code-Reviews)

---


<details open>
<summary><u>Strukturiert im Repository arbeiten:</u></summary>
Ein sauberes und strukturiertes Arbeiten im Repository ist die Grundlage für Zusammenarbeit und langfristige Wartbarkeit von Projekten. Klare Strukturen helfen nicht nur dabei, Ordnung zu halten, sondern erleichtern auch neuen Teammitgliedern den Einstieg und verringern das Risiko von Fehlern. Wichtige Aspekte sind dabei die Nutzung von Template-Repositories, um wiederkehrende Grundstrukturen bereitzustellen, das Festhalten von Abhängigkeiten in einer `requirements.txt`, sowie eine sinnvolle `.gitignore`, um unnötige oder sensible Dateien aus dem Versionskontrollsystem auszuschließen.

- [Template Repository verwenden:](https://github.com/HisQu/.github/wiki/GUIDE-Git#9-template-repositories) Ein Template-Repo bietet eine vordefinierte Struktur mit sinnvollen Standardeinstellungen, die bei neuen Projekten als Grundlage dienen. Das spart Zeit und sorgt für einheitliche Abläufe in Teams.
- [Requirements.txt pflegen:]( https://pip.pypa.io/en/stable/reference/requirements-file-format/) In dieser Datei werden alle benötigten Python-Pakete und ihre Versionen dokumentiert. Dadurch können andere Entwickler die gleiche Umgebung mit einem einzigen Befehl einrichten, was die Reproduzierbarkeit von Projekten sicherstellt.
- [.gitignore sinnvoll einsetzen:](https://github.com/HisQu/.github/wiki/GUIDE-Git#8-gitignore-benutzen) Mit einer `.gitignore`-Datei wird definiert, welche Dateien und Ordner nicht in die Versionskontrolle gelangen sollen – beispielsweise virtuelle Umgebungen, temporäre Dateien oder sensible Konfigurationsdateien. Das schützt vor Sicherheitsrisiken und hält das Repository schlank.

</details>


<details open>
<summary><u>Sicher mit den Projektressourcen umgehen:</u></summary>
Beim Programmieren ist ein sicherer Umgang mit Schlüsseln, Passwörtern und anderen sensiblen Zugangsdaten unverzichtbar. Diese sollten niemals direkt im Code hinterlegt oder in öffentlich zugänglichen Repositories geteilt werden, da sonst ein erhebliches Sicherheitsrisiko entsteht. Stattdessen empfiehlt es sich, auf bewährte Methoden zurückzugreifen, wie zum Beispiel die Verwendung von virtuellen Umgebungen, das Auslagern von Schlüsseln in ``.env``-Dateien oder die Nutzung sicherer Schnittstellen zur Verwaltung von API-Zugängen. Auf diese Weise bleiben Anwendungen flexibel, sensibel Daten geschützt und gleichzeitig wird das Risiko von Missbrauch oder Datenlecks stark reduziert. Die nachfolgenden Punkte sind dabei besonders essenziell für einen guten Workflow:


- [Virtuelle Umgebung nutzen:]( https://docs.python.org/3/library/venv.html), damit in dem Projektverzeichnis nötige Pakete, wenn nötig in den kompatiblen Versionen, installiert werden. 
- [``.env`` Dateien nutzen:]( https://pypi.org/project/python-dotenv/) In .env-Dateien können sensible Informationen wie Passwörter oder API-Schlüssel sicher abgelegt werden, ohne dass sie direkt im Quellcode stehen. Diese Dateien werden in der Regel nicht mit ins Repository hochgeladen und können mit Bibliotheken wie python-dotenv bequem in das Programm eingelesen werden. So bleibt der Code sauber und die Daten geschützt.
- [API Schlüssel richtig ablegen:](https://github.com/HisQu/.github/wiki/GUIDE-Git#maximen-für-alle-mit-git-unerfahrenen-entwickler) API-Schlüssel sind digitale Zugangstickets zu externen Diensten. Werden sie ungeschützt im Code gespeichert, können sie leicht in falsche Hände geraten. Stattdessen sollten sie in .env-Dateien oder speziellen Secret-Managern verwaltet werden. Damit wird sichergestellt, dass nur autorisierte Anwendungen und Personen Zugriff auf die Schnittstellen haben.



</details>

<details open>
<summary><u>Anwenderkomfort und Workflow verbessern:</u></summary>
Eine gute Projektstruktur endet nicht bei der technischen Organisation des Repositories, sondern sollte auch die **Benutzerfreundlichkeit** und den **Einstieg für neue Mitwirkende** berücksichtigen. Durch ergänzende Dokumentationen wie eine `Contributing.md` sowie eine klare Quickstart-Anleitung wird der Einstieg erleichtert, die Zusammenarbeit gefördert und der gesamte Workflow beschleunigt. 

- [Contributing.md bereitstellen:](https://github.com/HisQu/.github/wiki/GUIDE-Git#7-contribution-guide) Diese Datei definiert Richtlinien für Beiträge zum Projekt. Sie beschreibt, wie neue Features vorgeschlagen, Fehler gemeldet oder Pull Requests eingereicht werden sollen. Dadurch werden Missverständnisse vermieden und alle Beteiligten arbeiten nach denselben Standards, was die Qualität des Projekts sichert und die Zusammenarbeit effizienter macht.  
- [Quickstart Setup anbieten:](https://github.com/HisQu/.github/wiki/GUIDE%E2%80%90Quickstart) Eine schnelle und verständliche Schritt-für-Schritt-Anleitung ermöglicht es neuen Entwicklern oder Anwendern, das Projekt innerhalb weniger Minuten lokal lauffähig zu machen. Dies reduziert die Einstiegshürde, spart Zeit und sorgt für eine einheitliche Entwicklungsumgebung im Team.  
- **Effizienz durch Klarheit**: Mit diesen Hilfsdateien muss niemand lange suchen oder ausprobieren – alle wichtigen Informationen zum Start und zur Mitarbeit stehen an einer zentralen Stelle zur Verfügung. Das steigert nicht nur die Motivation neuer Mitwirkender, sondern senkt auch den Supportaufwand für erfahrene Teammitglieder.  

</details>




<br /><br />
[Zurück zur Wiki-Startseite](https://github.com/HisQu/.github/wiki)<br />
[Zurück zur HisQu-Landing-Page](https://github.com/HisQu)<br />
[zur HisQu-Webseite](https://www.hisqu.de/)<br />
