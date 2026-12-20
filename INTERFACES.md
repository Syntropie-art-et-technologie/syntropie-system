# Interfaces — les formats d'échange entre composants

Les composants du système échangent des artefacts documentés. Les formats sont ouverts, versionnables et rejouables.

| Échange | Format | Producteur → Consommateur |
|---|---|---|
| Registre documentaire | CSV + JSON (`registre.csv`, `registre.json`) | document-workflow → tableaux de suivi, tableurs |
| Journal des tentatives d'importation | Table SQLite `tentatives_import` (horodatage, acteur, fichier, empreinte, issue) | document-workflow → supervision |
| Dossiers consolidés | SQLite + exports CSV/JSON | data-bridge → lignage-qualite-flux, tableaux |
| Lignage | Événements OpenLineage (JSON) | lignage-qualite-flux → audit, gouvernance |
| Pack de connaissances | JSON (`connaissances.json` : unités avec identifiant, titre, mode, source, texte) | scripts de génération → concierge-epistemique, univers-syntropie-beta |
| Banque d'évaluation | JSONL (question, réponse attendue, sources autorisées, catégorie) | ai-evaluation-lab → campagnes, observabilite-llm |
| Registre d'échéances | SQLite + alertes datées | syntropie-registre-echeances → pilotage |
| Exposition aux assistants | Serveur MCP (JSON-RPC sur stdio) | syntropie-mcp-registre → assistants IA compatibles |
| Œuvres sérielles | PNG 800 × 1000 nommés « Objeto N.png », graine = numéro | objetos-generateur → collection, univers-syntropie-beta |

Règles communes : encodage UTF-8 ; dates au format ISO ; montants en centimes entiers dans les registres financiers ; chaque artefact porte sa provenance (fichier source, empreinte SHA-256 quand il s'agit d'un document).
