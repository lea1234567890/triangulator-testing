# Triangulator - Techniques de test

Projet réalisé en Master, dans le cadre d'un enseignement de techniques de test logiciel.

Ce projet implémente et teste un microservice Python autour d'un problème de triangulation. L'objectif principal était de produire un code testable, documenté et vérifié par plusieurs niveaux de tests.

## Compétences mises en avant

- Tests unitaires, tests d'intégration et tests de performance avec `pytest`.
- Structuration d'un projet Python avec `pyproject.toml`, `requirements.txt` et `Makefile`.
- Documentation technique et architecture logicielle.
- Sérialisation, logique métier et validation des entrées.
- Qualité de code avec outillage de lint et couverture.

## Contenu

- `src/` : code applicatif.
- `tests/` : tests unitaires, intégration et performance.
- `TP/` : sujet, plan, retours et fichiers de configuration.
- `docs/` : documentation générée.
- `ARCHITECTURE.md` : vue d'ensemble technique.

## Technologies

Python, pytest, coverage, ruff, Flask, Makefile, YAML.

## Lancement

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt -r dev_requirements.txt
pytest
```

## Notes

Les environnements virtuels, caches de tests et fichiers générés ont été retirés de la version publique.
