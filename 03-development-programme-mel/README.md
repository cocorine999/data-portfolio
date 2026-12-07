# Development Programme Monitoring & Evaluation — MEL

**Question business :** Comment mesurer l'avancement, les résultats et l'impact d'un programme de développement, et renforcer le pilotage par les résultats et la redevabilité ?

## Problème métier

Les programmes de développement (infrastructures, santé, éducation, assainissement) nécessitent un suivi rigoureux pour :
- mesurer l'avancement physique et financier ;
- comparer les résultats obtenus aux objectifs fixés ;
- évaluer l'impact à moyen/long terme ;
- rendre compte aux bailleurs et parties prenantes.

## Objectif

Concevoir un dispositif de suivi et d'évaluation permettant de mesurer l'avancement, les résultats et l'impact d'un programme de développement, avec des tableaux de bord et des rapports orientés décision.

## Données

| Source | Contenu | Usage |
|---|---|---|
| Plan de programme | Objectifs, résultats attendus, indicateurs, cibles | Référentiel de suivi |
| Données de suivi | Avancement physique, financier, jalons | KPI d'avancement |
| Données de résultats | Réalisations vs cibles (indicateurs de résultat) | Analyse d'écarts |
| Données d'impact | Indicateurs d'impact (à moyen/long terme) | Évaluation d'impact |
| Enquêtes terrain | Perception des bénéficiaires, qualité du service | Complément qualitatif |

**Note :** les données utilisées sont des échantillons anonymisés ou des données de démonstration.

## KPI définis

| KPI | Formule / définition | Décision éclairée |
|---|---|---|
| Taux d'avancement physique | % de réalisations physiques vs planning | Quels composants sont en retard ? |
| Taux d'avancement financier | % de dépenses vs budget engagé | Le budget est-il consommé au rythme prévu ? |
| Taux de réalisation des résultats | % d'indicateurs de résultat atteignant la cible | Quels résultats sont en écart ? |
| Écart objectif/résultat | Différence entre cible et réalisé (par indicateur) | Quels indicateurs nécessitent une action corrective ? |
| Indice d'impact | Score composite des indicateurs d'impact | L'impact du programme est-il au rendez-vous ? |

## Méthodologie

1. **Analyse du besoin** : identification des décisions de pilotage (arbitrage budgétaire, correction de trajectoire, reporting bailleurs).
2. **Modélisation du cadre logique** : objectifs → résultats → indicateurs → cibles → réalisations.
3. **Calcul des KPI** : requêtes SQL + mesures DAX dans Power BI.
4. **Conception du dashboard** : maquettes, choix des visuels, logique de navigation.
5. **Production du rapport** : analyse des écarts, évaluation de l'impact, recommandations.

## Dashboard

- **Page 1 — Vue d'ensemble** : KPI clés (avancement, résultats, impact) + état global du programme.
- **Page 2 — Analyse par composante** : avancement et résultats par composante/sous-composante.
- **Page 3 — Analyse des écarts** : indicateurs en écart, causes, actions correctives.

*Captures d'écran disponibles dans `dashboard/`.*

## Rapport

- **Rapport d'évaluation** (`reports/rapport_evaluation.pdf`) : analyse détaillée des écarts, évaluation de l'impact, recommandations.
- **Note de synthèse** (`reports/note_synthese.pdf`) : 1 page, messages clés et actions prioritaires.

## Structure du dossier

- 📁 **03-development-programme-mel/** *(dossier parent)*
  - 📄 [README.md](./README.md)
  - 📁 [data/](./data/)
  - 📁 [sql/](./sql/)
  - 📁 [notebooks/](./notebooks/)
  - 📁 [dashboard/](./dashboard/) — captures + lien vers le dashboard de suivi interactif
  - 📁 [reports/](./reports/) — rapports PDF/Word (évaluation, bilans)
  - 📁 [docs/](./docs/) — dictionnaire de données, méthodologie, cadre logique

## Limites & prochaines étapes

- **Limites** : données de démonstration, périmètre limité à un programme pilote.
- **Prochaines étapes** : intégration des données réelles, automatisation de l'actualisation, ajout d'alertes (seuils d'écart).

## Compétences mobilisées

MEL · KPI · Reporting · Analyse de performance · Power BI · Suivi-évaluation
