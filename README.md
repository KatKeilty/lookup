# Polymorphic Language Explorer / Explorateur Polymorphe de Langues

> **A small app to explore polymorphic and inherited attributes of languages / Une petite application pour explorer les attributs polymorphes et hérités des langues**

A bilingual-ready Python and web application prototype that models languages, scripts/alphabets, countries, CEFR proficiency levels, and learner memory metrics using object-oriented inheritance and polymorphism—backed by a global search interface and an interactive Sankey diagram for lineage and ancestry flows.

Une application prototype en Python et sur le web pour explorer les langues, les systèmes d'écriture/alphabets, les pays, les niveaux CECR et les données d'apprentissage à l'aide de l'héritage et du polymorphisme, avec une recherche globale et un diagramme de Sankey interactif pour la lignée.

---

## Features / Fonctionnalités

* **Polymorphic Search Cards / Cartes de recherche polymorphes:** A unified global search engine returns typed entity cards (`LanguageEntity`, `ScriptEntity`, `CountryEntity`) with entity-specific schemas and display logic instead of rigid `if/else` rendering branches.
* **Inheritance & Dynamic Resolution / Héritage et résolution dynamique:** Models shared attributes and specialized behaviors across language hierarchies, paired with a central `langue(...)` resolver/factory so callers do not manually assemble or misspell language records.
* **Sankey Lineage Visualizer / Visualiseur de lignée en Sankey:** Maps ancestry, language family/ID relationships, scripts, and regional links into source-target flow diagrams.
* **Multi-Source Linguistic & Learner Data / Données linguistiques et d'apprentissage:**
* **IDS (Intercontinental Dictionary Series):** Cross-linguistic IDs and lineage/family groupings.
* **LREC 2022 Writing System Metadata (`2022.lrec-1.538`):** Writing system and script metadata across language varieties (cached/ingested locally).
* **`r2country` (`country_language`):** Country-to-official-language mappings exported from R.
* **`cefrpy`:** CEFR (`A1`–`C2`) proficiency levels and lexical level checks.
* **Duolingo `halflife-regression`:** Learner recall and half-life decay metrics.



---

## Project Structure / Structure du projet

```text
.
├── data/
│   ├── country_language.json      # Exported from R package r2country
│   ├── ids_lineage.json           # Lineage nodes and flow links
│   ├── writing_systems.json       # Cached LREC 2022 / script metadata
│   └── hlr_summary.json           # Aggregated Duolingo half-life regression metrics
├── src/
│   ├── models/                    # Polymorphic card & entity classes
│   ├── resolver.py                # langue() and global search resolver
│   ├── sankey.py                  # Sankey node/link builder
│   ├── api.py                     # FastAPI backend (optional)
│   └── app_streamlit.py           # Interactive UI & Sankey view (optional)
├── tests/
├── README.md
└── pyproject.toml

```

---

## Data Preparation / Préparation des données

Because several sources come from R datasets, academic metadata, or research repositories, normalize them into local JSON/CSV files before running the app:

1. **Official Languages by Country (`r2country`):** Export `country_language` from R to JSON/CSV so Python loads it directly without invoking R on every query.
2. **IDS Lineage & Writing Systems:** Build a local lookup/index from your IDS lineage records and LREC 2022 (`aclanthology.org/2022.lrec-1.538`) writing system metadata rather than querying static archives live.
3. **CEFR & Duolingo Half-Life Regression:** Use `cefrpy` for `A1`–`C2` level handling and pre-aggregate recall/half-life summaries from `[github.com/duolingo/halflife-regression](https://github.com/duolingo/halflife-regression)`.

---

## Quick Start / Démarrage rapide

```bash
# 1. Clone the repository / Cloner le dépôt
git clone <your-repo-url>
cd <your-repo-directory>

# 2. Create and activate a virtual environment / Créer et activer un environnement virtuel
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# 3. Install dependencies / Installer les dépendances
pip install -e .

```

### Running the App / Lancer l'application

Depending on your interface setup, run either the interactive dashboard or the API service:

```bash
# Example: Streamlit UI
streamlit run src/app_streamlit.py

# Example: FastAPI backend
uvicorn src.api:app --reload

```

---

## Roadmap / Feuille de route

* [ ] Finalize `langue()` lookup and fuzzy/code matching across languages, scripts, and countries
* [ ] Add automated ingestion scripts for `country_language`, IDS lineage, LREC 2022 script metadata, and Duolingo `halflife-regression`
* [ ] Render polymorphic result cards in the global search UI
* [ ] Connect interactive Sankey lineage flows to selected language and script entities

---

## Sources & References / Sources et références

* **Intercontinental Dictionary Series (IDS):** 
```
Key, Mary Ritchie & Comrie, Bernard (eds.) 2023. The Intercontinental Dictionary Series. Leipzig: Max Planck Institute for Evolutionary Anthropology.
```
[IDS](https://github.com/intercontinental-dictionary-series/ids)
* **Writing Systems & Alphabets:** ACL Anthology LREC 2022 (`2022.lrec-1.538`) [API](https://aclanthology.org/faq/api/)
* **Official Languages by Country:** `country_language` (`r2country`) [r packg]( https://r-packages.io/datasets/country_language ) & [Wikipedia — List of official languages by country and territory](https://en.wikipedia.org/wiki/List_of_official_languages_by_country_and_territory)
* **CEFR Levels (`cefrpy`):** [pypi.org/project/cefrpy](https://pypi.org/project/cefrpy/)
* **Duolingo Half-Life Regression:** [github.com/duolingo/halflife-regression](https://github.com/duolingo/halflife-regression) 
```
@inproceedings{settles.acl16,
    Author = {B. Settles and B. Meeder},
    Booktitle = {Proceedings of the Association for Computational Linguistics (ACL)},
    Pages = {1848--1858},
    Publisher = {ACL},
    Title = {A Trainable Spaced Repetition Model for Language Learning},
    Year = {2016}
    DOI = {10.18653/v1/P16-1174},
    URL = {http://www.aclweb.org/anthology/P16-1174}
}
```