# Public Investment Intelligence — Portfolio & Decision Intelligence

**Question business :** Comment aider les décideurs à prioriser, suivre et piloter un portefeuille d'investissements publics de manière transparente et redevable ?

## Problème métier

Les décideurs publics doivent arbitrer entre de nombreux projets d'investissement, souvent dispersés dans plusieurs ministères et systèmes d'information. Ils manquent d'une vue consolidée pour :
- prioriser les projets à financer ou à relancer ;
- suivre l'avancement et identifier les retards ;
- détecter les risques et renforcer la redevabilité.

## Objectif

Concevoir une solution d'intelligence décisionnelle qui consolide les données de plusieurs systèmes institutionnels et produit des KPI, tableaux de bord et rapports orientés décision.

## Données

| Source | Contenu | Usage |
|---|---|---|
| BIP | Maturation, programmation et suivi des projets publics | KPI de maturation, avancement, délais |
| PIP/SIGFP | Portefeuille d'investissements publics | Consolidation du portefeuille |
| SIGP/PMIS | Suivi de l'exécution des projets | Avancement, jalons, risques |
| Suivi-évaluation | Résultats et indicateurs de performance | Analyse d'écarts |
| Enquêtes de gouvernance | Perception de la redevabilité | Indice de redevabilité |

**Note :** les données utilisées sont des échantillons anonymisés ou des données de démonstration, conformes aux règles de confidentialité.

## KPI définis

| KPI | Formule / définition | Décision éclairée |
|---|---|---|
| Taux de maturation | % de projets ayant atteint le seuil de maturation requis | Quels projets sont prêts à passer en phase de financement ? |
| Taux d'avancement | % d'avancement physique/financier vs planning | Quels projets sont en retard ? |
| Délai moyen de traitement | Durée moyenne entre soumission et validation | Où sont les goulots d'étranglement ? |
| Taux de projets à risque | % de projets avec alerte de risque (retard, surcoût, blocage) | Quels projets nécessitent une action immédiate ? |
| Indice de redevabilité | Score composite basé sur les enquêtes de gouvernance | La gouvernance du portefeuille s'améliore-t-elle ? |

## Méthodologie

1. **Analyse du besoin** : entretiens avec les parties prenantes (DGPD, analystes, décideurs) pour identifier les décisions à éclairer.
2. **Modélisation des données** : schéma en étoile (fait = projet, dimensions = ministère, secteur, phase, période).
3. **Calcul des KPI** : requêtes SQL + mesures DAX dans Power BI.
4. **Conception du dashboard** : maquettes, choix des visuels, logique de navigation.
5. **Production du rapport** : synthèse des insights et recommandations pour le décideur.

## Dashboard

- **Page 1 — Vue d'ensemble** : KPI clés (maturation, avancement, risques) + carte du portefeuille.
- **Page 2 — Analyse par ministère/secteur** : comparaison des performances, identification des retards.
- **Page 3 — Analyse des risques** : projets à risque, causes, actions recommandées.

*Captures d'écran disponibles dans `dashboard/`.*

## Rapport

- **Rapport d'analyse** (`reports/rapport_analyse.pdf`) : analyse détaillée des écarts, tendances et recommandations.
- **Synthèse décideur** (`reports/synthese_decideur.pdf`) : 1 page, messages clés et actions prioritaires.

## Structure du dossier
- 📁 **01-public-investment-intelligence/** *(dossier parent)*
  - 📄 [README.md](./README.md)
  - 📁 [data/](./data/)
  - 📁 [sql/](./sql/)
  - 📁 [notebooks/](./notebooks/)
  - 📁 [dashboard/](./dashboard/) — captures + lien vers le dashboard Power BI interactif
  - 📁 [reports/](./reports/) — rapports PDF/Word (analyse détaillée, bilans)
  - 📁 [docs/](./docs/) — dictionnaire de données, méthodologie, KPI

## Limites & prochaines étapes

- **Limites** : données de démonstration, périmètre limité à 3 ministères pilotes.
- **Prochaines étapes** : intégration des données réelles, automatisation de l'actualisation, extension à d'autres indicateurs.

## Compétences mobilisées

Analyse de données · KPI · Aide à la décision · Data governance · Power BI · SQL · Suivi-évaluation
