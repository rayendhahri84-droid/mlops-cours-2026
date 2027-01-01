# Mes notes du cours MLOps

## Reproduire le projet (Lab 1)
- Cloner le repo, puis `make up`, `make pf`, `uv sync` et `source .venv/bin/activate`.
- Configurer les identifiants du remote DVC avec `dvc remote modify --local` (jamais commités).
- Même cluster : `dvc pull` puis `dvc repro`.
- Autre cluster : `dvc repro` puis `dvc push`, sans commiter le `dvc.lock` régénéré.
