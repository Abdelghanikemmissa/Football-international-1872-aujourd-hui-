# Histoire du football international en données

**Business Intelligence | Master 1 Intelligence Artificielle | 2026–2027**

Université Cadi Ayyad – Faculté des Sciences Semlalia de Marrakech

## 1. Présentation du projet

Ce projet de Business Intelligence analyse l'évolution du football
international à partir de 49 945 matchs disputés entre le
30 novembre 1872 et le 6 octobre 2026.

L'objectif est de transformer les données brutes en indicateurs
permettant de comprendre les performances des équipes et
l'évolution du football international.

## 2. Objectifs

- Analyser l'avantage du terrain.
- Étudier l'évolution du nombre de buts par match.
- Comparer les performances des sélections nationales.
- Comparer les matchs amicaux et officiels.
- Analyser les séances de tirs au but.
- Étudier les confédérations et la répartition géographique des matchs.

## 3. Technologies utilisées

| Technologie | Utilisation |
|---|---|
| Python | Chargement et exportation des données |
| DuckDB | Stockage des données |
| dbt | Transformation, modélisation et tests |
| SQL | Manipulation et analyse des données |
| Power BI | Création du tableau de bord interactif |
| DAX | Calcul des indicateurs de performance |
| Pandas et Matplotlib | Création des visuels Python |

## 4. Architecture du projet

Le projet repose sur une architecture ELT.

Données CSV → DuckDB → dbt → Schéma en étoile → Power BI

Les transformations sont organisées en trois couches :

- **Staging** — Nettoyage et typage des données.
- **Intermediate** — Application des règles métier.
- **Marts** — Construction du modèle dimensionnel.

Le modèle contient une table de faits, quatre dimensions
et une vue dédiée aux performances des équipes.

## 5. Structure du projet

| Fichier ou dossier | Description |
|---|---|
| data/raw/ | Données brutes |
| models/staging/ | Nettoyage des données |
| models/intermediate/ | Transformations intermédiaires |
| models/marts/ | Schéma en étoile |
| seeds/ | Données de référence |
| tests/ | Tests de qualité |
| exports/ | Fichiers CSV destinés à Power BI |
| dashboard/ | Tableau de bord Power BI et PDF |
| load_raw.py | Chargement des données dans DuckDB |
| export_marts.py | Exportation des données finales |
| dbt_project.yml | Configuration du projet dbt |

## 6. Installation et exécution

### Prérequis

- Python 3.10 ou supérieur
- Power BI Desktop
- DuckDB et dbt

### Installation des dépendances

```bash
python -m pip install duckdb dbt-core dbt-duckdb pandas matplotlib numpy
```

### Configuration

Copier le fichier `profiles.yml.example` sous le nom `profiles.yml`
à la racine du projet.

### Exécution du pipeline

```bash
python load_raw.py
dbt debug --profiles-dir .
dbt build --profiles-dir .
```

Après une exécution réussie des tests, exporter les données.

```bash
python export_marts.py
```

### Documentation dbt

```bash
dbt docs generate --profiles-dir .
dbt docs serve --profiles-dir .
```

## 7. Tableau de bord Power BI

Le rapport contient 10 pages.

| Page | Contenu |
|---|---|
| 1 | Page de garde |
| 2 | Panorama du football international |
| 3 | L'avantage du terrain |
| 4 | L'évolution de l'offensivité |
| 5 | Le Panthéon des Nations |
| 6 | Amicaux et tirs au but |
| 7 | Le Choc des Confédérations |
| 8 | Les Grandes Époques du Football |
| 9 | La Géographie du Football |
| 10 | Enseignements et recommandations |

Les pages d'analyse disposent de trois filtres interactifs :

- Décennie
- Confédération
- Catégorie de tournoi

La dernière page présente une synthèse globale indépendante
des filtres.

### Consultation du rapport

- [Rapport Power BI](dashboard/football_bi_project.pbix)
- [Rapport PDF](dashboard/football_bi_project.pdf)

Pour afficher les visuels Python, configurer l'environnement
Python dans Power BI Desktop.

Pour actualiser les données, adapter les chemins des fichiers
CSV dans Power Query au dossier `exports/`.

## 8. Principaux résultats

| Indicateur | Résultat |
|---|---:|
| Nombre total de matchs | 49 945 |
| Buts par match | 2,94 |
| Victoires à domicile | 50,73 % |
| Matchs sur terrain neutre | 13 276 |
| Part des matchs amicaux | 36,57 % |
| Séances de tirs au but | 699 |
| Sélections participantes | 337 |
| Année record | 2024 – 1 231 matchs |

Le taux de victoire à domicile est calculé sur les
36 669 matchs disputés hors terrain neutre.

L'année 2026 est partielle.

## 9. Qualité des données

Le projet intègre 35 tests dbt portant notamment sur :

- L'unicité des clés primaires.
- L'absence de valeurs nulles obligatoires.
- L'intégrité référentielle.
- La cohérence des scores et des résultats.
- La validité des catégories et des confédérations.

Les 35 tests ont réussi lors de la dernière exécution enregistrée.

## 10. Sources des données

- [International Football Results – Mart Jürisoo, Kaggle](https://www.kaggle.com/datasets/martj42/international-football-results-from-1872-to-2017)
- Wikipédia pour l'enrichissement des confédérations et des catégories de tournois.

Données arrêtées au 6 octobre 2026.

Licence des résultats Kaggle : CC0.
Licence des données dérivées de Wikipédia : CC BY-SA 4.0.

## 11. Équipe du projet

| Membre | Contribution |
|---|---|
| Ismail FADYL | Nettoyage, transformations intermédiaires, tests dbt, documentation et visualisation |
| Abdelghani KEMMISSA | Modélisation dimensionnelle, enrichissement des données et visualisation |

Les deux membres ont participé à la définition des indicateurs,
à la conception du tableau de bord et à la préparation de la soutenance.

**Encadrant :** Pr. Jihad ZAHIR

## 12. Utilisation de l'intelligence artificielle

Claude et ChatGPT ont été utilisés comme outils d'assistance
pour la rédaction, la documentation, les vérifications et
la préparation des scripts Python.