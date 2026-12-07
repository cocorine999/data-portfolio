# BIP Insights — Portfolio Intelligence

**Question business :** Comment donner aux décideurs une visibilité claire sur la performance du BIP et soutenir le pilotage opérationnel du portefeuille de projets publics ?

## Problème métier

Le BIP (Base Intégrée Programmable des Idées de Projet) centralise les projets publics, mais les décideurs ont besoin d'une vue synthétique pour :
- suivre la performance globale du portefeuille ;
- identifier les tendances (progression, retards, blocages) ;
- détecter les zones de friction et prioriser les actions.

## Objectif

Concevoir une solution d'analyse et de pilotage de la performance du BIP à partir d'indicateurs, de tableaux de bord et d'analyses de tendance.

## Données

| Source | Contenu | Usage |
|---|---|---|
| BIP | Maturation, programmation, suivi des projets publics | KPI de pilotage, tendances |
| Historique des statuts | Évolution des phases (soumission, validation, rejet) | Analyse des flux et délais |
| Métadonnées projets | Ministère, secteur, budget, phase | Segmentation et comparaison |

**Note :** les données utilisées sont des échantillons anonymisés ou des données de démonstration.

## KPI définis

| KPI | Formule / définition | Décision éclairée |
|---|---|---|
| Taux de progression global | % moyen d'avancement de l'ensemble du portefeuille | Le portefeuille avance-t-il au rythme attendu ? |
| Taux de projets en retard | % de projets dépassant le délai cible | Quels projets nécessitent une relance ? |
| Délai moyen par phase | Durée moyenne entre chaque changement de statut | Où sont les goulots d'étranglement ? |
| Taux de conversion par phase | % de projets passant d'une phase à la suivante | Quelles phases freinent le plus la maturation ? |
| Tendance mensuelle | Évolution du volume de projets soumis/validés | La dynamique du portefeuille s'améliore-t-elle ? |

## Méthodologie

1. **Analyse du besoin** : identification des décisions de pilotage (relance, réallocation, arbitrage).
2. **Extraction et nettoyage** : requêtes SQL sur les tables BIP, gestion des doublons et valeurs manquantes.
3. **Calcul des KPI** : mesures DAX dans Power BI (taux, délais, tendances).
4. **Conception du dashboard** : maquettes, choix des visuels, logique de navigation multi-pages.
5. **Production du rapport** : analyse des écarts et recommandations opérationnelles.

## Dashboard

- **Page 1 — Vue d'ensemble** : KPI clés (progression, retards, volume) + tendance mensuelle.
- **Page 2 — Analyse par phase** : entonnoir de conversion, délais moyens, identification des goulots.
- **Page 3 — Analyse par ministère/secteur** : comparaison des performances, focus sur les retards.

*Captures d'écran disponibles dans `dashboard/`.*

## Rapport

- **Rapport d'analyse des écarts** (`reports/rapport_ecarts.pdf`) : analyse détaillée des écarts entre cible et réalisé, causes et recommandations.
- **Note de synthèse** (`reports/note_synthese.pdf`) : 1 page, messages clés et actions prioritaires.

## Structure du dossier
```text
02-bip-insights/
├── README.md
├── [data/](./data/)                  ← échantillons / script de génération
├── sql/                   ← requêtes SQL (extraction, calcul des KPI)
├── notebooks/             ← analyse Python / Jupyter
├── dashboard/             ← captures Power BI + lien vers version publiée
├── reports/               ← rapports PDF / Word
└── docs/                  ← dictionnaire de données, méthodologie
```
- [data/](./data/) — échantillons / script de génération
- [sql/](./sql/) — requêtes SQL
- [dashboard/](./dashboard/) — captures Power BII
- 📁 [data/](./data/) — échantillons / script de génération
- 📁 [data/](./data/) — échantillons / script de génération
- 📁 [sql/](./sql/) — requêtes SQL (extraction, calcul des KPI)
- 📁 [notebooks/](./notebooks/) — analyse Python / Jupyter
- 📁 [dashboard/](./dashboard/) — captures Power BI + lien version publiée
- 📁 [reports/](./reports/) — rapports PDF / Word
- 📁 [docs/](./docs/) — dictionnaire de données, méthodologie

## Structure du dossier

- 📁 **02-bip-insights/** *(dossier parent)*
  - 📄 [README.md](./README.md)
  - 📁 [data/](./data/) — échantillons / script de génération
  - 📁 [sql/](./sql/) — requêtes SQL (extraction, calcul des KPI)
  - 📁 [notebooks/](./notebooks/) — analyse Python / Jupyter
  - 📁 [dashboard/](./dashboard/) — captures Power BI + lien version publiée
  - 📁 [reports/](./reports/) — rapports PDF / Word
  - 📁 [docs/](./docs/) — dictionnaire de données, méthodologie
 
## Limites & prochaines étapes

- **Limites** : données de démonstration, périmètre limité à une période de 12 mois.
- **Prochaines étapes** : intégration des données réelles, automatisation de l'actualisation, ajout d'alertes (seuils de retard).

## Compétences mobilisées

Power BI · SQL · KPI · Data visualisation · Reporting · Analyse de tendances
