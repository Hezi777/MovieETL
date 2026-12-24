<h1 align="center">MovieETL</h1>

<p align="center">
  A pipeline that turns raw IMDb data dumps into a clean PostgreSQL schema.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python_3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/github/license/Hezi777/MovieETL?style=for-the-badge" alt="MIT license">
</p>

<p align="center">
  <a href="#how-it-works">How it works</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#tech-stack">Tech stack</a> ·
  <a href="#schema">Schema</a>
</p>

IMDb publishes its catalogue as wide TSV files, with `\N` for missing values and genres packed into one column. This notebook extracts the files, cleans them with pandas, and loads two related tables you can query.

![Entity diagram: movies has many movie_genres](assets/erd_screenshot.png)

## How it works

| Step | What happens |
|---|---|
| **Extract** | Reads `title.basics.tsv` and `title.ratings.tsv` |
| **Transform** | Turns `\N` into nulls, fixes types, keeps movies only, and splits genres into rows |
| **Load** | Creates the tables with SQLAlchemy and bulk-inserts the data |

Giving each genre its own row means "every drama since 2010" is a join, not a text search:

```sql
SELECT m.title, m.year, m.average_rating
FROM movies m
JOIN movie_genres g ON g.movie_id = m.movie_id
WHERE g.genre = 'Drama' AND m.year >= 2010
ORDER BY m.num_votes DESC;
```

## Getting started

You need Python 3.11 or later and a PostgreSQL database.

```bash
git clone https://github.com/Hezi777/MovieETL.git
cd MovieETL
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt notebook
```

The requirements were pinned on Windows. On macOS or Linux, activate with `source venv/bin/activate` and install the libraries directly, because the pinned list includes the Windows-only `pywin32`:

```bash
pip install pandas SQLAlchemy psycopg2-binary notebook
```

Then:

1. Download the two files from [IMDb's datasets page](https://developer.imdb.com/non-commercial-datasets/) and unpack them.
2. Create an empty database, then run `jupyter notebook` and open `ETL file.ipynb`.
3. Change the two `read_csv` paths and the `create_engine` URL to your own, and run every cell in order.

## Tech stack

| Layer | Technology |
|---|---|
| Language | Python 3.11 or later |
| Transform | pandas, NumPy |
| Database | PostgreSQL, SQLAlchemy, psycopg2 |
| Environment | Jupyter Notebook |

## Schema

**`movies`**

| Column | Type | Description |
|---|---|---|
| `movie_id` | text | IMDb title ID |
| `title` | text | Primary title |
| `is_adult` | boolean | Adult-only flag |
| `year` | integer | Release year |
| `runtime_minutes` | integer | Length in minutes |
| `average_rating` | float | IMDb rating, 0 to 10 |
| `num_votes` | integer | Number of votes |

**`movie_genres`**

| Column | Type | Description |
|---|---|---|
| `id` | serial | Primary key |
| `movie_id` | text | References `movies.movie_id` |
| `genre` | text | One genre per row |

## License

[MIT](LICENSE). This is an independent learning project, not affiliated with IMDb. The datasets are covered by IMDb's own terms.
