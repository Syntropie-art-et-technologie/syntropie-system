# Déploiement — installer et reprendre le système

## Principes

- **Bibliothèque standard d'abord** : la majorité des composants Python tournent sans dépendance externe ; les dépendances réelles sont déclarées par dépôt (`requirements.txt`, `package.json`).
- **Aucun secret dans le code** : les clés d'API se lisent dans l'environnement (`GEMINI_API_KEY` pour l'adaptateur du concierge) ; un mode dégradé déterministe fonctionne sans aucune clé.
- **Données fictives par défaut** : chaque démonstrateur embarque son corpus d'exemple, régénérable par script.

## Installation type (composant Python)

```bash
git clone https://github.com/Syntropie-art-et-technologie/document-workflow
cd document-workflow
python3 -m unittest discover -s tests   # la suite doit être verte avant tout usage
python3 cli.py --db demo.db import data/corpus
python3 cli.py --db demo.db stats
```

## Installation type (composant web)

```bash
git clone https://github.com/Syntropie-art-et-technologie/univers-syntropie-beta
cd univers-syntropie-beta
python3 -m http.server 8000   # site statique, zéro serveur applicatif
```

## Reprise par une autre équipe

Chaque dépôt porte son README (compréhension et contact), ses résultats publiés quand ils existent, sa licence MIT et ses tests. Les formats d'échange entre composants sont documentés dans INTERFACES.md ; les statuts de maturité, dans SYSTEM-STATUS.md. La reprise commence par l'exécution des suites de tests du dépôt concerné.
