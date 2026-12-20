# Architecture — comment les composants s'articulent

Le système Syntropie articule huit familles de composants autour d'un principe unique : **chaque automatisation produit des artefacts vérifiables et laisse la décision finale à un humain nommé**.

## Les trois niveaux d'emploi

1. **Fonction** — un composant isolé automatise une opération (contrôle documentaire, extraction d'échéances, marquage de transparence).
2. **Sous-système** — une chaîne de composants prend en charge un traitement complet, de la source brute à l'indicateur piloté.
3. **Système intégré** — plusieurs chaînes servent une mission institutionnelle (programme de résidences, pilotage d'un lieu, médiation d'archives).

## Flux types

**Chaîne documentaire** : sources (courriels, fichiers) → triage et qualification → traitement documentaire avec validation humaine → registre des échéances → tableau de suivi. La validation humaine est un composant de la chaîne : un dossier portant des alertes non résolues ne peut pas être approuvé.

**Chaîne de données** : sources hétérogènes → consolidation et rapprochement → lignage et contrats de qualité → indicateurs et prévisions. Chaque indicateur reste retraçable jusqu'à ses lignes sources.

**Chaîne de connaissances** : archives structurées → pack de connaissances cité → assistant documentaire qui répond depuis le corpus et s'abstient hors corpus → expérience immersive qui fait circuler les mêmes pièces. Le pack de connaissances est aujourd'hui partagé, à l'identique, entre le concierge épistémique et l'univers immersif : c'est la première intégration réelle du système.

**Supervision transversale** : évaluation des assistants (banques de questions, contrôle des citations, abstention), observabilité (traçage, incidents), contrôle des coûts d'IA. La supervision s'applique aux autres chaînes comme aux systèmes des clients.

## Principes d'articulation

- **Artefacts avant interfaces** : les composants échangent des fichiers et des registres documentés (CSV, JSON, SQLite) avant toute API ; chaque échange est rejouable.
- **Idempotence démontrée** : une seconde synchronisation ou un réimport ne crée aucune entrée injustifiée — propriété testée, pas seulement affirmée.
- **Abstention comme comportement** : un composant qui ne sait pas le dit et journalise la tentative ; le silence et la fusion en silence sont exclus.
- **Réversibilité** : chaque chaîne peut être arrêtée, exportée et reprise par une autre équipe ; les formats sont ouverts et documentés dans INTERFACES.md.
