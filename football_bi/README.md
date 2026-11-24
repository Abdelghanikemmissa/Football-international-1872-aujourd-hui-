# Histoire du football international en données

Projet de fin de module Business Intelligence : Master IA (M1), Faculté des Sciences Semlalia, Université Cadi Ayyad, Marrakech.
Réalisé par FADYL Ismail et Abdelghani KEMMISSA. Encadré par le Pr. Jihad ZAHIR. Année 2026-2027.

## 1. Objectif

Comment le football international a-t-il évolué depuis 1872 ? Le projet répond à cinq questions : l'avantage du terrain, le caractère offensif du jeu, la domination des sélections, le poids des matchs amicaux et l'effet des tirs au but. Il livre un pipeline ELT (dbt + DuckDB) et un tableau de bord Power BI.

## 2. Architecture

```
CSV bruts (Kaggle) → DuckDB (schéma raw) → dbt staging → dbt intermediate → dbt marts → Power BI
```

| Couche | Contenu |
|---|---|
| `staging` | `stg_results`, `stg_shootouts`, `stg_goalscorers`, `stg_former_names` : nettoyage et typage. |
| `intermediate` | `int_matches`, `int_goals`, `int_shootouts` : noms normalisés, clé de match, buteurs agrégés, tirs au but rattachés. |
| `marts` | `fact_match`, `dim_date`, `dim_team`, `dim_tournament`, `dim_venue` et la vue `v_team_match` (schéma en étoile). |
| `seeds` | `confederations`, `tournament_category`, `former_extra`. |

Le projet compte 13 modèles, 3 seeds, 4 sources et 19 tests dbt ou plus (voir `dbt build`).

## 3. Prérequis

- Python 3.10 ou plus
- `dbt-core` et `dbt-duckdb`
- Power BI Desktop (avec Python configuré pour les visuels du tableau de bord : `pandas`, `matplotlib`, `numpy`)

## 4. Installation

```bash
git clone <URL-DU-DEPOT>
cd <dossier-du-depot>/football_bi

python -m venv .venv
# Windows : .venv\Scripts\activate      Linux/macOS : source .venv/bin/activate
pip install dbt-core dbt-duckdb
```

Copier `profiles.yml.example` vers le dossier des profils dbt :
- Windows : `C:\Users\<nom>\.dbt\profiles.yml`
- Linux et macOS : `~/.dbt/profiles.yml`

Vérifier la connexion :

```bash
dbt debug
```

## 5. Chargement des données (E et L)

1. Télécharger les 4 CSV depuis Kaggle : <https://www.kaggle.com/datasets/martj42/international-football-results-from-1872-to-2017> (`results.csv`, `shootouts.csv`, `goalscorers.csv`, `former_names.csv`).
2. Les placer dans le dossier `data/raw/`.
3. Les charger dans DuckDB (base `dev.duckdb`, schéma `raw`) depuis le dossier `football_bi` :

```bash
python load_raw.py
```

## 6. Exécution

```bash
dbt seed              # charge les 3 seeds
dbt build             # exécute modèles et tests (doit finir avec ERROR=0)
dbt docs generate     # génère la documentation
dbt docs serve        # l'ouvre dans le navigateur (http://localhost:8080)
```

## 7. Tests

- `unique` et `not_null` sur chaque clé primaire.
- `relationships` sur chaque clé étrangère de `fact_match` (y compris `shootout_winner_key`) et de `v_team_match`.
- `not_null` et `accepted_values` sur la confédération (`dim_team`) et la catégorie (`dim_tournament`).
- Tests métier (dossier `tests/`) : un seul résultat par match (`assert_one_outcome`), `total_goals = home_score + away_score` (`assert_total_goals`), le vainqueur des tirs au but joue le match (`assert_shootout_winner_is_playing`).

Un test qui échoue bloque l'export vers Power BI.

## 8. Choix de nettoyage

- Types corrigés et espaces supprimés. `results.csv` : 49 945 matchs, sans doublon ni score manquant.
- Un triplet (date, domicile, extérieur) est répété (Tahiti – Nouvelle-Calédonie, 1974) : `match_key` est un hachage avec un numéro d'ordre.
- `country` garde l'ancien nom pour 893 matchs. `former_names` couvre 30 des 32 noms ; Manchuria et Yemen AR sont ajoutés dans le seed `former_extra`.
- Neuf équipes disparues restent à part (`is_historical`). L'URSS et la RFA sont enregistrées sous Russie et Allemagne, comme dans la source.
- La confédération est celle d'aujourd'hui, appliquée à toute l'histoire (par exemple l'Australie est classée AFC).
- Une séance de tirs au but sur 700 n'a pas de match correspondant : elle est écartée.
- Les buteurs ne couvrent que 15 540 matchs (31 %) : les compteurs valent NULL hors couverture.

## 9. Tableau de bord

Le fichier `dashboard/football_bi_project.pbix` contient une page de garde, 8 pages d'analyse et une page d'enseignements. Les filtres (décennie, confédération, catégorie de tournoi) sont communs à toutes les pages. Pour l'ouvrir :
1. Exécuter le pipeline (section 6), puis exporter les marts en CSV dans le dossier `exports/` :

```bash
python export_marts.py
```

2. Ouvrir le `.pbix` dans Power BI Desktop et actualiser les données.

## 10. Sources et licences

| Source | Licence |
|---|---|
| Kaggle, M. Jürisoo, *International football results from 1872 to 2017* | CC0-1.0 |
| Seeds `confederations` et `tournament_category` (constitués par le groupe, d'après Wikipédia) | CC BY-SA 4.0 |

## 11. Contribution de chaque membre

| Membre | Contribution |
|---|---|
| **FADYL Ismail** | **Pipeline dbt, qualité et documentation.** Couches `staging` (`stg_results`, `stg_shootouts`, `stg_goalscorers`, `stg_former_names`) et `intermediate` (`int_matches`, `int_goals`, `int_shootouts`) : nettoyage, typage, normalisation des noms de sélections, clé de match. Tests dbt (clés, relations, tests métier). Documentation : descriptions des modèles et des colonnes, `dbt docs`, graphe de dépendances, README. **Tableau de bord :** les trois dernières pages d'analyse (Le Choc des Confédérations, L'Évolution des Époques, La Géographie du Football). |
| **Abdelghani KEMMISSA** | **Modèle dimensionnel et enrichissements.** Couche `marts` : table de faits `fact_match`, dimensions `dim_date`, `dim_team`, `dim_tournament`, `dim_venue` et vue `v_team_match`. Seeds `confederations`, `tournament_category` et `former_extra` (sources externes, provenance et licence). **Tableau de bord :** les cinq premières pages d'analyse (Panorama, Avantage du terrain, Offensivité, Panthéon des Nations, Amicaux et Tirs au but). |
| **Les deux membres** (*) | Problématique et KPI, schéma en étoile et Livrable 2, page de garde, page d'enseignements et recommandations, navigation du tableau de bord, préparation de la soutenance. |


## 12. Déclaration d'usage de l'IA générative

Claude (Anthropic) a servi d'aide à la rédaction, à la mise en forme LaTeX, au contrôle des données, à l'écriture des scripts Python des visuels Power BI et à la rédaction de la documentation. Chaque élément livré a été relu et peut être expliqué par les membres du groupe.
