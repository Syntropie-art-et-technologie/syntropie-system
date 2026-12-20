# syntropie-system — l'architecture du système Syntropie

**Syntropie** est une agence parisienne de production et d'ingénierie culturelle. Son laboratoire public construit des composants logiciels vérifiables — traitement documentaire, intégration de données, archives interrogeables, évaluation d'assistants IA, expériences immersives — que ce dépôt articule en **un système employable**.

Chaque composant porte un statut de maturité explicite, chaque résultat de démonstration est reproduit par des tests, et les données des démonstrateurs sont fictives, présentées comme telles. Au 20 décembre 2026 : 36 dépôts de composants, 315 tests reproduits (245 Python, 70 Node).

## Employer le système : trois niveaux

| Niveau | Forme d'emploi | Exemple |
|---|---|---|
| 1 — **Fonction** | Automatiser une opération précise, sur un périmètre délimité | Contrôler un lot de documents avant approbation humaine (document-workflow) |
| 2 — **Sous-système** | Prendre en charge une chaîne complète de traitement | Consolider cinq sources, tracer la qualité, piloter les indicateurs (data-bridge → lignage-qualite-flux → tableau-vivant-culture) |
| 3 — **Système intégré** | Articuler plusieurs fonctions autour d'une mission institutionnelle | Administrer un programme de résidences de bout en bout (démonstration A, feuille de route ci-dessous) |

L'offre d'entrée unique : **diagnostic d'automatisation avec prototype, 1 200 € HT** — syntropie.art@gmail.com.

## Cartographie des composants — huit familles

Statuts : **Recherche** (hypothèse et expérimentation) · **Prototype** (fonctionnement local démontré) · **Vérifié** (tests reproductibles et résultats publiés) · **Intégré** (échange réel de données avec un autre composant) · **Pilote client** · **Production**. Le détail vit dans [SYSTEM-STATUS.md](SYSTEM-STATUS.md).

### 01 — Opérations · automatiser et contrôler les processus

| Dépôt | Fonction | Statut |
|---|---|---|
| [document-workflow](https://github.com/Syntropie-art-et-technologie/document-workflow) | Traitement documentaire avec validation humaine, registre unique par empreinte, journal des tentatives | Vérifié |
| [dossier-express](https://github.com/Syntropie-art-et-technologie/dossier-express) | Documents d'une structure + règlement d'un appel → dossier de candidature structuré et vérifié | Prototype |
| [generateur-dossiers-appels](https://github.com/Syntropie-art-et-technologie/generateur-dossiers-appels) | Montage de dossiers d'appels à projets : citations obligatoires, budget équilibré, validation humaine | Vérifié |
| [syntropie-registre-echeances](https://github.com/Syntropie-art-et-technologie/syntropie-registre-echeances) | Registre des obligations et échéances : extraction des dates, alertes, double contrôle | Prototype |
| [syntropie-triage-courriels](https://github.com/Syntropie-art-et-technologie/syntropie-triage-courriels) | Qualification des courriels entrants, file de validation humaine, aucun envoi automatique | Prototype |

### 02 — Données · connecter et fiabiliser les sources

| Dépôt | Fonction | Statut |
|---|---|---|
| [data-bridge](https://github.com/Syntropie-art-et-technologie/data-bridge) | Intégration de cinq sources culturelles : synchronisation, rapprochement, qualité, traçabilité | Vérifié |
| [lignage-qualite-flux](https://github.com/Syntropie-art-et-technologie/lignage-qualite-flux) | Lignage OpenLineage, contrats de données, propagation d'erreur tracée | Vérifié |
| [pipeline-data-culture](https://github.com/Syntropie-art-et-technologie/pipeline-data-culture) | Pipeline de données culturelles | Prototype |
| [syntropie-api-evenements](https://github.com/Syntropie-art-et-technologie/syntropie-api-evenements) | API d'événements culturels | Prototype |

### 03 — Connaissances · structurer et interroger la mémoire

| Dépôt | Fonction | Statut |
|---|---|---|
| [archive-atlas](https://github.com/Syntropie-art-et-technologie/archive-atlas) | Archives culturelles interrogeables : catalogue, métadonnées, relations | Vérifié |
| [concierge-epistemique](https://github.com/Syntropie-art-et-technologie/concierge-epistemique) | Assistant documentaire qui répond depuis un corpus cité et s'abstient hors corpus | Vérifié · Intégré (corpus partagé avec l'univers) |
| [agent-ia-documentaire](https://github.com/Syntropie-art-et-technologie/agent-ia-documentaire) | Agent documentaire avec citations | Prototype |
| [syntropie-mcp-registre](https://github.com/Syntropie-art-et-technologie/syntropie-mcp-registre) | Serveur MCP exposant le registre Syntropie aux assistants IA | Prototype |

### 04 — Décision · analyser, prévoir et piloter

| Dépôt | Fonction | Statut |
|---|---|---|
| [prevision-frequentation](https://github.com/Syntropie-art-et-technologie/prevision-frequentation) | Prévision de fréquentation évaluée en chronologie, intervalles, pilotage | Prototype |
| [syntropie-prevision-frequentation](https://github.com/Syntropie-art-et-technologie/syntropie-prevision-frequentation) | Prévision de fréquentation pour lieux culturels | Prototype |
| [syntropie-mlops-prevision](https://github.com/Syntropie-art-et-technologie/syntropie-mlops-prevision) | Cycle de vie ML reproductible pour la prévision | Prototype |
| [syntropie-dashboard-vivant](https://github.com/Syntropie-art-et-technologie/syntropie-dashboard-vivant) | Tableau de bord vivant pour institutions culturelles | Prototype |
| [tableau-vivant-culture](https://github.com/Syntropie-art-et-technologie/tableau-vivant-culture) | Tableau de bord d'un lieu culturel, modèle en étoile prêt pour Power BI | Prototype |
| [syntropie-vision-lieux](https://github.com/Syntropie-art-et-technologie/syntropie-vision-lieux) | Vision par ordinateur anonymisée pour lieux culturels | Prototype |
| [flux-vision-lieux](https://github.com/Syntropie-art-et-technologie/flux-vision-lieux) | Flux de visiteurs : comptages agrégés anonymisés par construction | Prototype |

### 05 — Supervision IA · évaluer les systèmes automatisés

| Dépôt | Fonction | Statut |
|---|---|---|
| [ai-evaluation-lab](https://github.com/Syntropie-art-et-technologie/ai-evaluation-lab) | Évaluation reproductible d'assistants IA : références, citations, abstention, versions | Vérifié |
| [observabilite-llm](https://github.com/Syntropie-art-et-technologie/observabilite-llm) | Observabilité d'un assistant documentaire : traçage, banque de cas, incidents | Prototype |
| [agent-control-room](https://github.com/Syntropie-art-et-technologie/agent-control-room) | Supervision d'agents : orchestration et contrôle | Prototype |
| [syntropie-agents-orchestres](https://github.com/Syntropie-art-et-technologie/syntropie-agents-orchestres) | Agents orchestrés sous supervision | Prototype |
| [syntropie-couts-ia](https://github.com/Syntropie-art-et-technologie/syntropie-couts-ia) | Contrôle des dépenses d'IA : coût par tâche, anomalies, plafonds | Prototype |

### 06 — Recherche-création · produire des expériences et des formes

| Dépôt | Fonction | Statut |
|---|---|---|
| [univers-syntropie-beta](https://github.com/Syntropie-art-et-technologie/univers-syntropie-beta) | Sculpture cybernétique navigable : espace continu, 368 images, 133 poésies en circulation | Vérifié · Intégré (corpus partagé avec le concierge) |
| [objetos-generateur](https://github.com/Syntropie-art-et-technologie/objetos-generateur) | Générateur de la série *Objetos* : loi de sérialisation, cadre fixe, dérive lente | Vérifié |
| [dataviz-resonance](https://github.com/Syntropie-art-et-technologie/dataviz-resonance) | Visualisation de données, champ de résonance | Prototype |
| [design-system-syntropie](https://github.com/Syntropie-art-et-technologie/design-system-syntropie) | Système de design Syntropie | Prototype |

### 07 — Recherche spécialisée · applications sectorielles

| Dépôt | Fonction | Statut |
|---|---|---|
| [diagnostic-facturation-2027](https://github.com/Syntropie-art-et-technologie/diagnostic-facturation-2027) | Préparation à la facturation électronique obligatoire (PME/micro, 1er septembre 2027) | Prototype |
| [syntropie-marquage-ia](https://github.com/Syntropie-art-et-technologie/syntropie-marquage-ia) | Transparence IA (AI Act, article 50) : marquage, registre, traçabilité | Prototype |
| [ai-governance-register](https://github.com/Syntropie-art-et-technologie/ai-governance-register) | Registre de gouvernance IA | Recherche |
| [syntropie-knowledge-agent-web3](https://github.com/Syntropie-art-et-technologie/syntropie-knowledge-agent-web3) | Assistant documentaire sourcé sur la documentation publique Web3 | Recherche |
| [syntropie-reconciliation-desk](https://github.com/Syntropie-art-et-technologie/syntropie-reconciliation-desk) | Rapprochement de trésorerie sur données synthétiques | Recherche |
| [syntropie-lecture-constitutions](https://github.com/Syntropie-art-et-technologie/syntropie-lecture-constitutions) | Analyse des textes normatifs des IA, histoire des concepts | Recherche |

### 08 — Infrastructure · accélérer la construction

| Dépôt | Fonction | Statut |
|---|---|---|
| [syntropie-starter](https://github.com/Syntropie-art-et-technologie/syntropie-starter) | Kit de démarrage pour prototypes institutionnels : FastAPI, SQLite, front statique, gabarits | Prototype |

## Trois démonstrations intégrées — feuille de route

**A — Administration d'un programme de résidences.** Chaîne : syntropie-triage-courriels → document-workflow → syntropie-registre-echeances → tableau-vivant-culture. Preuve à produire : une commande unique exécute un scénario fictif complet et génère un registre, une liste d'exceptions et un tableau de suivi. Mission type : diagnostic à 1 200 € HT, puis intégration selon le périmètre.

**B — Pilotage des données d'un lieu culturel.** Chaîne : data-bridge → lignage-qualite-flux → tableau-vivant-culture → prevision-frequentation. Preuve à produire : une donnée de billetterie suivie de bout en bout, ses transformations, l'origine d'un indicateur et l'effet d'une correction, avec les mêmes identifiants d'entrée.

**C — Archives vivantes et médiation immersive.** Chaîne : archive-atlas → concierge-epistemique → univers-syntropie-beta. État : le pack de connaissances du concierge et celui de l'univers sont aujourd'hui identiques et partagés ; la synchronisation automatisée et le branchement d'Archive Atlas forment l'étape suivante. Mission type : dispositif numérique de médiation associant archives, recherche documentaire, direction artistique et expérience immersive.

## Documents du système

| Document | Question à laquelle il répond |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | Comment les composants s'articulent-ils ? |
| [CATALOG.md](CATALOG.md) | Quel module répond à quel besoin ? |
| [INTERFACES.md](INTERFACES.md) | Quels formats permettent aux composants de communiquer ? |
| [DELIVERY.md](DELIVERY.md) | Comment une mission est-elle conduite et réceptionnée ? |
| [DEPLOYMENT.md](DEPLOYMENT.md) | Comment installer et reprendre le système ? |
| [SYSTEM-STATUS.md](SYSTEM-STATUS.md) | Quelles fonctions sont démontrées, partielles ou prévues ? |

## Contact

Syntropie — agence de production et d'ingénierie culturelle, Paris · Fondateur : Jackson Cardoso Leite · syntropie.art@gmail.com · [syntropie.netlify.app](https://syntropie.netlify.app)

Code publié sous licence MIT (fichier `LICENSE`). Les œuvres (images, poésies) restent la propriété de Jackson Cardoso Leite.
