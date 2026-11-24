{% docs __overview__ %}

# Histoire du football international en données

Projet de fin de module Business Intelligence : Master IA (M1), Faculté des Sciences Semlalia, Université Cadi Ayyad, Marrakech.
Équipe : FADYL Ismail, Abdelghani KEMMISSA. Encadrant : Pr. Jihad ZAHIR.

## Problématique
Comment le football international a-t-il évolué depuis 1872 ? Avantage du terrain, nombre de buts, domination des sélections, poids des matchs amicaux et tirs au but.

## Architecture ELT
CSV bruts (Kaggle) → DuckDB (schéma `raw`) → dbt `staging` → dbt `intermediate` → dbt `marts` (schéma en étoile) → Power BI.

| Couche | Rôle |
|---|---|
| `staging` | Nettoyage et typage des 4 fichiers bruts (une vue par source). |
| `intermediate` | Règles métier : noms des sélections normalisés, clé de match, buteurs agrégés par match, tirs au but rattachés au match. |
| `marts` | Schéma en étoile : `fact_match` (un match joué), 4 dimensions et la vue `v_team_match` (une ligne par équipe et par match). |

## Sources de données
- Kaggle, M. Jürisoo, *International football results from 1872 to 2017* (licence CC0-1.0).
- Seeds `confederations` et `tournament_category` : constitués par le groupe d'après Wikipédia (licence CC BY-SA 4.0).

## Choix de modélisation à connaître
- `fact_match` : un match international joué avec un score. Les mesures sont additives, les KPI sont des ratios calculés dans Power BI.
- `dim_team` est une dimension à rôles multiples : équipe à domicile, équipe à l'extérieur, vainqueur des tirs au but.
- La confédération est celle d'aujourd'hui, appliquée à toute l'histoire.
- Les buteurs ne couvrent que 31 % des matchs : les compteurs de penalties et de buts contre son camp valent NULL hors couverture.

{% enddocs %}
