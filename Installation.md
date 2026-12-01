# Installer et utiliser gestion-notes

## Prérequis
- Git
- Python et pip

## Cloner le dépôt
```bash
git clone https://github.com/keyce-b3-g9-versioning/gestion-notes.git
cd gestion-notes
```

## Créer l’environnement et installer les dépendances
```bash
python -m venv .venv
```

Sous Windows PowerShell :
```powershell
.\.venv\Scripts\Activate.ps1
```

Sous Git Bash sur Windows :
```bash
source .venv/Scripts/activate
```

Sous Linux ou macOS :
```bash
source .venv/bin/activate
```

Puis installer le projet et ses dépendances de développement :
```bash
pip install -e ".[dev]"
```

## Lancer le classement
```bash
python -m gestion_notes donnees/exemple.csv
python -m gestion_notes donnees/exemple.csv --export classement.csv
```

L’option d’export JSON (`--json classement.json`) est en cours de revue dans la [PR #43](https://github.com/keyce-b3-g9-versioning/gestion-notes/pull/43); elle sera disponible après sa fusion.

## Vérifier le projet
```bash
pytest -q
ruff check .
```