# 🎬 Netflix Data Pipeline — Bronze → Silver → Gold Architecture

A full end-to-end **data engineering pipeline** for the Netflix Titles dataset. Raw CSV data is ingested via Python, loaded into **Microsoft SQL Server**, cleaned and normalized through a layered SQL pipeline, and finally surfaced as analytics-ready **Gold tables** and **BI views** — all following the **Medallion Architecture** (Bronze → Silver → Gold).

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [Dataset](#-dataset)
- [Requirements](#-requirements)
- [Setup & How to Run](#-setup--how-to-run)
- [Pipeline — Layer by Layer](#-pipeline--layer-by-layer)
- [Database Schema](#-database-schema)
- [Gold Tables & Views](#-gold-tables--views)
- [Analytical Queries](#-analytical-queries)
- [Data Quality](#-data-quality)
- [Troubleshooting](#-troubleshooting)

---

## 📋 Project Overview

| Item | Detail |
|------|--------|
| **Dataset** | Netflix Movies & TV Shows (Kaggle — 8,807 rows) |
| **Source** | `shivamb/netflix-shows` via `kagglehub` |
| **Database** | Microsoft SQL Server (local instance) |
| **Ingestion** | Python + pandas + SQLAlchemy |
| **Transformation** | T-SQL (normalization, deduplication, null handling) |
| **Output** | 5 Gold tables, 2 BI views, 7 analytical queries |
| **Architecture** | Medallion (Bronze / Silver / Gold) |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         DATA SOURCES                                │
│              Kaggle Dataset  /  netflix_titles.csv                  │
└───────────────────────────┬─────────────────────────────────────────┘
                            │  Python (kagglehub + pandas + SQLAlchemy)
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│  🥉 BRONZE LAYER  —  Netflix_raw                                    │
│  Raw data, exactly as received. NVARCHAR for Unicode support.       │
│  8,807 rows · 12 columns · no transformation                        │
└───────────────────────────┬─────────────────────────────────────────┘
                            │  T-SQL: STRING_SPLIT · ROW_NUMBER · CAST
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│  🥈 SILVER LAYER  —  Normalized & Cleaned Tables                    │
│                                                                     │
│   Netflix (main)      netflix_director    netflix_cast              │
│   netflix_country     netflix_listed_in                             │
│                                                                     │
│  Deduplication · Date conversion · NULL handling · Normalization    │
└───────────────────────────┬─────────────────────────────────────────┘
                            │  T-SQL: Aggregations · CTEs · JOINs
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│  🥇 GOLD LAYER  —  Analytics-Ready Tables & Views                   │
│                                                                     │
│   gold_director_summary    gold_country_analysis                    │
│   gold_genre_metrics       gold_yearly_trends                       │
│   gold_cast_popularity                                              │
│                                                                     │
│   Views: vw_netflix_complete · vw_top_content                       │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 📁 Project Structure

```
Netflix-Data-Pipeline/
│
├── netflix_data.ipynb          # Python ingestion: Kaggle download → SQL Server
├── netflix_pipeline.sql        # Full pipeline: Bronze → Silver → Gold (T-SQL)
├── Netflix_Data.sql            # Exploratory SQL: analysis queries & investigations
│
├── netflix_titles.csv          # Source dataset (8,807 Netflix titles)
│
└── README.md
```

---

## 📊 Dataset

**Source:** [Netflix Movies and TV Shows — Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)

| Column | Type | Description | Nulls |
|--------|------|-------------|-------|
| `show_id` | NVARCHAR(10) | Unique content ID (e.g. `s1`) | 0 |
| `type` | VARCHAR(10) | `Movie` or `TV Show` | 0 |
| `title` | NVARCHAR(200) | Title — supports Unicode (Korean, Arabic, etc.) | 0 |
| `director` | NVARCHAR(250) | Director name(s), comma-separated | 2,634 |
| `cast` | NVARCHAR(1000) | Cast members, comma-separated | 825 |
| `country` | NVARCHAR(150) | Country/countries of production, comma-separated | 831 |
| `date_added` | VARCHAR(30) | Date added to Netflix (raw string) | 10 |
| `release_year` | INT | Original release year | 0 |
| `rating` | VARCHAR(10) | Content rating (e.g. `TV-MA`, `PG-13`) | 4 |
| `duration` | VARCHAR(20) | `90 min` for movies · `2 Seasons` for shows | 3 |
| `listed_in` | NVARCHAR(100) | Genre(s), comma-separated | 0 |
| `description` | NVARCHAR(1000) | Short synopsis (max 248 chars in this dataset) | 0 |

> `director`, `cast`, `country`, and `listed_in` are multi-value comma-separated fields — they are each split into their own normalized lookup table in the Silver layer.

---

## ⚙️ Requirements

### Software

- Python 3.8+
- Microsoft SQL Server (Developer or Express edition — both free)
- ODBC Driver 17 for SQL Server → [Download here](https://learn.microsoft.com/en-us/sql/connect/odbc/download-odbc-driver-for-sql-server)
- Jupyter Notebook / JupyterLab
- SQL Server Management Studio (SSMS) or Azure Data Studio

### Python Packages

```bash
pip install kaggle kagglehub pandas sqlalchemy pyodbc
```

---

## 🚀 Setup & How to Run

### Step 1 — Configure Kaggle API *(optional — CSV is already included)*

1. Go to [kaggle.com](https://www.kaggle.com) → Account → **Create New API Token**
2. Place the downloaded `kaggle.json` in:
   - **Windows:** `C:\Users\<YourName>\.kaggle\`
   - **Linux/macOS:** `~/.kaggle/`

> You can skip this step entirely — `netflix_titles.csv` is already in the repo.

### Step 2 — Update the SQL Server Connection String

Open `netflix_data.ipynb` and replace the server name with your own:

```python
# Replace DESKTOP-6HRT637 with your SQL Server instance name
connection_string = "mssql+pyodbc://YOUR_SERVER_NAME/master?driver=ODBC+Driver+17+for+SQL+Server"
```

For SQL Server with username/password authentication:

```python
connection_string = "mssql+pyodbc://username:password@server/database?driver=ODBC+Driver+17+for+SQL+Server"
```

### Step 3 — Run the Python Notebook

Open `netflix_data.ipynb` in Jupyter and run all cells (`Kernel → Restart & Run All`).

The notebook will:
1. Download the dataset from Kaggle (or use the local CSV)
2. Load all 8,807 rows into `dbo.Netflix_raw` on SQL Server with proper Unicode types
3. Print a data quality summary (null counts, max description length)
4. Verify that Unicode rows are stored correctly (e.g. Korean-title `s5023`)

### Step 4 — Run the SQL Pipeline

Open `netflix_pipeline.sql` in **SSMS** or **Azure Data Studio** and press **F5** (Execute All).

This automatically runs the entire Bronze → Silver → Gold pipeline.

### Step 5 — Explore with Analytical Queries *(optional)*

Open `Netflix_Data.sql` for standalone exploratory queries used during development.

---

## 🗃️ Database Schema

```
Netflix_raw  ──────────────────────────────────  [Bronze]
│
├── netflix_director   (show_id, director)        [Silver]
├── netflix_cast       (show_id, cast)            [Silver]
├── netflix_country    (show_id, country)         [Silver]
├── netflix_listed_in  (show_id, listed_in)       [Silver]
│
└── Netflix            (main cleaned table)       [Silver]
    │
    ├── gold_director_summary                     [Gold]
    ├── gold_country_analysis                     [Gold]
    ├── gold_genre_metrics                        [Gold]
    ├── gold_yearly_trends                        [Gold]
    └── gold_cast_popularity                      [Gold]

Views:
├── vw_netflix_complete   (all Silver tables joined — one row per title)
└── vw_top_content        (top 100 titles by cast size)
```

## 🔍 Analytical Queries

Seven business questions are answered in both SQL files:

| # | Business Question |
|---|-------------------|
| **Q1** | Which directors have made both Movies and TV Shows on Netflix? |
| **Q2** | Which country produces the most comedy movies? |
| **Q3** | For each year, which director added the most movies to Netflix? |
| **Q4** | What is the average movie duration per genre? |
| **Q5** | Which directors have made both Horror and Comedy movies? |
| **Q6** | Categorize all movies as Epic (>150 min), Short Film (<30 min), or Standard |
| **Q7** | How many Movies and TV Shows were added to Netflix each year? |

---

## 🛠️ Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| `No module named pyodbc` | ODBC driver not installed | `pip install pyodbc` + install ODBC Driver 17 from Microsoft |
| `Login failed for user` | Wrong server name in connection string | Update `YOUR_SERVER_NAME` in the notebook |
| Korean / Unicode titles show `???` | Column typed as `VARCHAR` instead of `NVARCHAR` | Already handled — `sql_types` dict enforces `NVARCHAR` |
| `STRING_SPLIT` not recognized | SQL Server version < 2016 | Upgrade to SQL Server 2016+ (free Express edition available) |
| Duplicate rows after second pipeline run | Silver tables already exist from first run | The `DROP TABLE IF EXISTS` blocks at the top of the pipeline handle this — just re-run from the top |
| `kagglehub` download fails | `kaggle.json` not configured | Skip Kaggle setup — use the `netflix_titles.csv` already included in the repo |
| Gold tables are empty | Queries run before Silver was built | Always run `netflix_pipeline.sql` fully before querying Gold tables |

---

## 🧰 Tech Stack

| Tool | Role |
|------|------|
| **Python 3.12** | Ingestion orchestration |
| **pandas** | CSV reading and DataFrame handling |
| **SQLAlchemy** | SQL Server connection and bulk inserts |
| **kagglehub** | Automated dataset download from Kaggle |
| **Microsoft SQL Server** | Database engine for all three layers |
| **T-SQL** | Data transformation, normalization, analytics |
| **SSMS / Azure Data Studio** | SQL script execution environment |
| **Jupyter Notebook** | Interactive Python ingestion environment |

---

## 📝 License

This project uses the [Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) dataset published on Kaggle under the **CC0: Public Domain** license. All project code is for educational and portfolio purposes.
