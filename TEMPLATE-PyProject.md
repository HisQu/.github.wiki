# TEMPLATE PyProject

> **Minimal `pyproject.toml` für neue Python-Projekte**  
> Vollständige Erklärung: [[Pythonprojekt Standards | GUIDE Best Coding Practices#Pythonprojekt Standards]]

## Ordnerstruktur (src-layout)

```
project-name/
├── src/
│   └── your_package/
│       ├── __init__.py
│       ├── main.py
│       └── ...
├── tests/
├── pyproject.toml          # ← Dieses Template
├── README.md
└── .gitignore
```

## Minimal `pyproject.toml`

```toml
# === Build System ===========================
[build-system]
requires = ["setuptools>=68", "wheel"]
build-backend = "setuptools.build_meta"

# === Project Metadata ====================
[project]
name = "your-project"
version = "0.1.0"
description = "Kurze Projektbeschreibung"
readme = "README.md"
requires-python = ">=3.10"
license = { text = "MIT" }
authors = [
    { name = "Vorname Nachname", email = "email@example.org" }
]

# === Dependencies ========================
dependencies = [
    # Core packages
    "requests>=2.31",
    "pandas>=2.0",
    
    # Git Submodules (Development)
    # "gta @ git+ssh://git@github.com/HisQu/GTA.git@main",
    
    # Git Submodules (Production - mit commit hash)
    # "gta @ git+ssh://git@github.com/HisQu/GTA.git@abc123def",
]

# === Optional Dependencies ===============
[dependency-groups]
dev = [
    "pytest>=8",
    "black>=24",
    "ruff>=0.5",
    "mypy>=1.10",
]

# === Package Discovery ===================
[tool.setuptools.packages.find]
where = ["src"]
include = ["*"]
```

## Setup & Verwendung

```bash
# 1. Virtual environment erstellen
python -m venv .venv
source .venv/bin/activate  # Linux/macOS
# .venv\Scripts\activate   # Windows

# 2. Editable install (Entwicklung)
pip install -e ".[dev]"

# 3. Projekt ausführen
python -m your_package.main
```

## Migration von requirements.txt

```bash
# Alt:
pip install -r requirements.txt
pip install -r dev-requirements.txt

# Neu:
pip install -e ".[dev]"
```

**Migrationsschritte:**
1. Pakete aus `requirements.txt` → `[project.dependencies]`
2. Dev-Pakete → `[dependency-groups.dev]`  
3. Code nach `src/your_package/` verschieben
4. `__init__.py` erstellen

## Häufige Anpassungen

```toml
# Nur für Webapps:
[project]
dependencies = [
    "fastapi>=0.115",
    "uvicorn[standard]>=0.30",
]

# CLI Tools:
[project.scripts]
mytool = "your_package.cli:main"

# Zusätzliche Dateien einschließen:
[tool.setuptools.package-data]
"your_package" = ["data/*.json", "templates/*.html"]
```

## Troubleshooting

| Problem | Lösung |
|---------|---------|
| `ModuleNotFoundError` | `__init__.py` in `src/your_package/` erstellen |
| Paket nicht gefunden | `where = ["src"]` in `[tool.setuptools.packages.find]` prüfen |
| Import funktioniert nicht | `from your_package import ...` statt `from . import ...` |
| Git Submodule SSH-Fehler | SSH-Key für GitHub konfigurieren oder HTTPS verwenden |

---

**Siehe auch:**  
- [[Best Coding Practices | GUIDE Best Coding Practices#Pythonprojekt Standards]] für Details
- [[GitHub Guide | GUIDE GitGuide#Submodules]] für Git Submodules