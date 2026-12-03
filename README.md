<div align="center">

# IMDb Analytics

### Projet de Business Intelligence et de Machine Learning appliqué au cinéma

**Python · DuckDB · dbt · Streamlit · Plotly · scikit-learn**

*De données IMDb brutes à un entrepôt décisionnel, un tableau de bord interactif et un modèle de prédiction des notes.*

</div>

---

## 1. Présentation du projet

**IMDb Analytics** est un projet académique de Business Intelligence qui exploite les jeux de données publics IMDb pour étudier la production cinématographique, les genres et les évaluations des films.

Le projet couvre l'ensemble d'une chaîne analytique : chargement des données, exploration SQL, préparation et modélisation dimensionnelle, vérification de la qualité, visualisation interactive et expérimentation de Machine Learning.

**Le tableau de bord a été réalisé avec Streamlit et Plotly, et non avec Power BI.** Une démonstration de l'application est prévue lors de la présentation du projet.

## 2. Objectifs

- Centraliser les données IMDb dans une base analytique DuckDB.
- Construire un modèle dimensionnel de type étoile avec dbt.
- Calculer des indicateurs : nombre de films, films notés, note moyenne, votes et durée.
- Étudier la production par année, par décennie et par genre.
- Contrôler la qualité et la cohérence des données avec des tests dbt.
- Proposer une exploration interactive à l'aide de Streamlit et Plotly.
- Comparer un modèle de référence à un modèle Random Forest pour estimer la note moyenne IMDb.

## 3. Technologies utilisées

| Technologie | Rôle dans le projet |
|---|---|
| Python 3.11 | Chargement, exploration, préparation et automatisation |
| pandas / NumPy | Manipulation et transformation des données |
| DuckDB | Stockage et requêtage analytique local |
| dbt Core + dbt-duckdb | Transformations SQL, modèles et tests de qualité |
| Streamlit | Interface web du tableau de bord interactif |
| Plotly | Graphiques interactifs du dashboard |
| Jupyter Notebook | Expérimentation et évaluation du modèle prédictif |
| scikit-learn | Modèle de référence et Random Forest |
| joblib | Sauvegarde du modèle entraîné pour Streamlit |
| Git / GitHub | Versionnement et partage du code et de la documentation |

## 4. Sources de données

Les données proviennent des [jeux de données non commerciaux d'IMDb](https://developer.imdb.com/non-commercial-datasets/), accessibles depuis [datasets.imdbws.com](https://datasets.imdbws.com/).

Deux jeux de données sont exploités :

- **`title.basics.tsv`** : identifiant IMDb, titre, catégorie, année de sortie, durée et genres.
- **`title.ratings.tsv.gz`** : note moyenne et nombre de votes.

Le périmètre analytique se concentre sur les titres dont `titleType = 'movie'`.

> Les données IMDb sont soumises à leurs conditions d'utilisation. Les fichiers bruts et la base DuckDB complète ne sont pas inclus dans le dépôt Git pour limiter sa taille. Les résultats chiffrés reflètent une extraction donnée et sont susceptibles de varier lors d'une mise à jour des sources.

## 5. Architecture et pipeline analytique

```mermaid
flowchart TD
    A[IMDb : title.basics et title.ratings] --> B[Python : charger_imdb.py]
    B --> C[(DuckDB : tables brutes)]
    C --> D[dbt : staging]
    D --> E[dbt : modèle dimensionnel]
    E --> F[Tests de qualité dbt]
    E --> G[Streamlit + Plotly : tableau de bord]
    E --> H[Jupyter + scikit-learn : entraînement ML]
    H --> I[Modèle Random Forest sauvegardé]
    I --> G
```

### Principales transformations

1. **Ingestion** : chargement des fichiers IMDb dans les tables `raw_title_basics` et `raw_title_ratings` avec `charger_imdb.py`.
2. **Exploration** : vérification des volumes, catégories de titres et valeurs manquantes avec `explorer_imdb.py`.
3. **Staging dbt** : création des vues `stg_films` et `stg_ratings`.
4. **Data marts dbt** : construction des dimensions, de la table de faits et de la table de liaison des genres.
5. **Contrôles** : tests d'unicité, de non-nullité et d'intégrité référentielle.
6. **Restitution** : exploitation de l'entrepôt via Streamlit et apprentissage automatique via Jupyter.

## 6. Modèle dimensionnel

Le modèle analytique comprend :

| Table | Description |
|---|---|
| `dim_film` | Identifiant, titres et attribut adulte du film |
| `dim_date` | Année et décennie de sortie |
| `dim_genre` | Référentiel des genres cinématographiques |
| `fait_film` | Film, année, durée, note moyenne, votes et indicateurs de comptage |
| `pont_film_genre` | Association entre films et genres, avec poids de répartition |

La table de liaison est nécessaire, car **un film peut appartenir à plusieurs genres**. Les totaux calculés par genre peuvent donc se recouper.

```mermaid
erDiagram
    dim_film ||--|| fait_film : identifie
    dim_date ||--o{ fait_film : classe_par_annee
    dim_film ||--o{ pont_film_genre : possede
    dim_genre ||--o{ pont_film_genre : categorise

    dim_film {
        string tconst PK
        string titre
        string titre_original
        boolean adulte
    }
    dim_date {
        int annee PK
        int decennie
    }
    dim_genre {
        int genre_key PK
        string nom_genre
    }
    fait_film {
        string tconst FK
        int annee FK
        int duree_minutes
        float note_moyenne
        bigint nb_votes
        int nombre_films
        int film_note
    }
    pont_film_genre {
        string tconst FK
        int genre_key FK
        float poids
    }
```

*Schéma logique simplifié du modèle dimensionnel. Le lien entre `dim_film` et `fait_film` est établi via `tconst`.*

## 7. Tableau de bord interactif Streamlit

L'application `app.py` permet d'explorer les indicateurs et les données de manière interactive. Elle comporte **six rubriques** :

| Rubrique | Fonctionnalités principales |
|---|---|
| **Vue globale** | KPI, évolution annuelle du nombre de films, répartition par genre |
| **Analyse des genres** | Volumes par genre, notes moyennes, tableau comparatif et export CSV |
| **Analyse temporelle** | Production par décennie et évolution des notes moyennes |
| **Classement des films** | Top 10, seuil minimum de votes, recherche par titre et distribution des notes |
| **Qualité des données** | Analyse des valeurs manquantes et rappel des tests dbt |
| **Prédiction ML** | Saisie des caractéristiques d'un film, estimation de note et métriques du modèle |

Les pages d'analyse proposent notamment des filtres sur la **période**, les **genres** et, pour le classement, le **nombre minimum de votes**.

**Les captures d'écran ne sont volontairement pas incluses dans ce README : le dashboard sera présenté et manipulé en direct lors de la soutenance.**

## 8. Résultats de l'analyse

Les résultats suivants ont été obtenus lors du traitement de l'extraction IMDb utilisée dans le projet :

| Indicateur | Valeur observée |
|---|---:|
| Enregistrements chargés dans `raw_title_basics` | 12 958 477 |
| Enregistrements chargés dans `raw_title_ratings` | 1 731 756 |
| Films identifiés (`movie`) | 760 795 |
| Films disposant d'une note | 351 716 |
| Note IMDb moyenne des films notés | 6,15 / 10 |
| Votes cumulés des films | 1 308 501 754 |
| Tests dbt | **16 réussis sur 16** |

### Qualité des données

L'analyse globale des **760 795 films** met en évidence les valeurs absentes suivantes :

| Attribut | Valeurs manquantes | Proportion |
|---|---:|---:|
| Année de sortie | 112 721 | 14,82 % |
| Durée | 270 401 | 35,54 % |
| Note moyenne | 409 079 | 53,77 % |

La présence de données manquantes n'implique pas nécessairement une erreur de chargement ; elle doit être prise en compte dans l'interprétation des indicateurs et la préparation du dataset Machine Learning.

## 9. Machine Learning : estimation d'une note IMDb

Le notebook `notebooks/prediction.ipynb` étudie la prédiction de la **note moyenne IMDb**, à partir de caractéristiques de films disponibles dans les données :

- Année de sortie ;
- Durée, transformée avec `log1p` ;
- Genres, représentés par des variables binaires.

Les films sans année, durée ou note ont été exclus de cette expérimentation. **321 958 films** ont été extraits avant le traitement des genres manquants. L'apprentissage utilise les films antérieurs à **2015** et l'évaluation les films à partir de **2015** ; Random Forest a été entraîné sur un échantillon reproductible des données d'apprentissage.

### Comparaison dans le notebook

| Modèle | MAE (plus faible = meilleure) | R² (plus élevé = meilleur) |
|---|---:|---:|
| Baseline (prédiction de la moyenne) | 1,2140 | -0,0049 |
| Random Forest Regressor | **0,9996** | **0,2542** |

Random Forest réduit ici la MAE d'environ **17,7 %** par rapport à la baseline. Ces résultats indiquent une amélioration, mais un pouvoir explicatif encore limité.

**Note de reproductibilité :** lors d'une exécution ultérieure affichée dans Streamlit, l'artefact ML chargé indiquait **MAE = 1,0034** et **R² = 0,2456**. Le README conserve séparément les mesures du notebook et celles de cet artefact ; une nouvelle exécution cohérente du pipeline permettra, si nécessaire, de les harmoniser.

Une prédiction individuelle issue d'une démonstration Streamlit a produit une **note estimée de 6,22 / 10** pour un film fictif défini par son année, sa durée et ses genres. Il s'agit d'une estimation expérimentale, non d'une note IMDb réellement obtenue.

### Limites du modèle

- Les notes IMDb traduisent les évaluations des utilisateurs ; elles ne mesurent pas les recettes ni la rentabilité d'un film.
- Le modèle ne considère que l'année, la durée et les genres ; il ne capte pas de nombreux facteurs influençant la réception d'un film.
- Les données utilisées constituent une photographie IMDb, et non un historique de ce qui était connu avant chaque sortie : la séparation temporelle ne suffit pas à garantir une véritable prévision *avant sortie*.
- Les métriques mesurées sur un ensemble de test ne représentent pas une marge d'erreur garantie pour chaque prédiction.

## 10. Organisation du dépôt

```text
projet-bi-imdb/
├── app.py
├── charger_imdb.py
├── explorer_imdb.py
├── verifier_faits.py
├── requirements.txt
├── README.md
├── data/
│   ├── raw/                 # fichiers IMDb à télécharger localement
│   └── export/
├── docs/                    # documentation et besoins / KPI
├── notebooks/
│   └── prediction.ipynb
├── models_ml/
│   └── modele_imdb.pkl      # si le modèle est inclus dans le dépôt
└── warehouse/
    └── imdb_analytics/
        ├── dbt_project.yml
        └── models/
            ├── staging/
            └── marts/
```

*L'arborescence est simplifiée : les fichiers bruts, la base générée `dev.duckdb`, les environnements virtuels et les répertoires temporaires ne sont pas destinés au dépôt Git.*

## 11. Installation et exécution

Prérequis : **Python 3.11**, Git et accès aux données IMDb. Les commandes ci-dessous sont adaptées à **Git Bash sous Windows**.

### 11.1. Cloner le projet

```bash
git clone https://github.com/eyamechergui-prog/projet-bi-imdb.git
cd projet-bi-imdb
```

### 11.2. Installer les dépendances Python

```bash
python -m venv .venv
source .venv/Scripts/activate
python -m pip install -r requirements.txt
```

### 11.3. Télécharger les jeux de données IMDb

Télécharger les jeux de données depuis <https://datasets.imdbws.com/> et les placer dans `data/raw/`. Le script de chargement utilisé par le projet attend notamment :

```text
data/raw/title.basics.tsv
data/raw/title.ratings.tsv.gz
```

Si `title.basics` est fourni sous forme compressée (`.tsv.gz`), le décompresser avant le chargement, sauf adaptation explicite du script `charger_imdb.py`.

### 11.4. Alimenter DuckDB

```bash
python charger_imdb.py
```

Le script construit les tables brutes dans `warehouse/imdb_analytics/dev.duckdb`.

### 11.5. Construire et tester les modèles dbt

```bash
cd warehouse/imdb_analytics
dbt debug
dbt run --select stg_films stg_ratings dim_film dim_date dim_genre pont_film_genre fait_film
dbt test --select dim_film dim_date dim_genre fait_film pont_film_genre
cd ../..
```

**Configuration dbt :** une configuration `dbt-duckdb` fonctionnelle est nécessaire dans le profil local `~/.dbt/profiles.yml` ; elle doit pointer sur la base DuckDB du projet. Ajuster le profil au chemin d'installation utilisé.

### 11.6. Démarrer Streamlit

```bash
python -m streamlit run app.py
```

Accéder au dashboard depuis le navigateur : **<http://localhost:8501>**.

La page **Prédiction ML** nécessite également `models_ml/modele_imdb.pkl`, produit par le notebook `notebooks/prediction.ipynb`. Si le modèle n'est pas fourni dans le dépôt, il doit être entraîné puis sauvegardé localement avant utilisation. Ne charger que des modèles `joblib` provenant de sources de confiance.

## 12. Tests et validation

Lors de l'exécution réalisée pour le projet, **16 tests dbt sur 16 ont réussi**. Les contrôles portent sur les contraintes documentées dans les modèles (notamment `unique`, `not_null` et `relationships`).

Ces résultats confirment le respect des tests configurés ; ils ne garantissent pas, à eux seuls, l'exhaustivité ou la perfection des données sources.

## 13. Perspectives d'amélioration

- Enrichir les variables disponibles pour la modélisation prédictive.
- Comparer davantage d'algorithmes et valider les performances sur plusieurs périodes.
- Automatiser davantage le téléchargement, les transformations et les tests.
- Améliorer la gestion des observations manquantes et atypiques.
- Étudier le déploiement de l'application Streamlit lorsque la gestion des données sera adaptée à un hébergement distant.

## 14. Conclusion

Ce projet met en pratique une chaîne complète de **Business Intelligence**, depuis des données IMDb brutes jusqu'à leur exploitation dans un tableau de bord interactif, en passant par un **entrepôt dimensionnel DuckDB/dbt** et des **contrôles de qualité**. Il complète l'analyse descriptive par une expérimentation de **Machine Learning** permettant d'évaluer les possibilités et les limites de la prédiction des notes des films.

**Le code et la documentation sont disponibles dans ce dépôt. Une démonstration du dashboard Streamlit est prévue lors de la présentation orale.**

---

**Projet académique — IMDb Analytics**  
**Dépôt GitHub :** https://github.com/eyamechergui-prog/projet-bi-imdb
