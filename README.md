# Tweet Search: Flask + PostgreSQL full-text search over 31.5M tweets

[![CI](https://github.com/Luis-Heredia-Vasquez/csci143-final-project-clean/actions/workflows/build.yml/badge.svg)](https://github.com/Luis-Heredia-Vasquez/csci143-final-project-clean/actions/workflows/build.yml)

**Live demo:** https://tweet-search-app.vercel.app/

> The live demo runs on a sample of the **200,000 newest tweets** from the full **31.5 million tweet** dataset, so it fits on a free hosted database. The full dataset runs on the course server with the same code and schema.

A Twitter-style web app for browsing, posting, and searching tweets, built for CSCI143 (Big Data). The focus is making a large PostgreSQL database fast: every page is backed by an index chosen for its query, and each plan was checked with `EXPLAIN`.

![Demo](docs/demo.gif)

## Features

- **Home feed**: the newest tweets, 20 per page.
- **Ranked full-text search**: results ordered by relevance, with matching words highlighted.
- **"Did you mean...?" suggestions**: misspelled searches suggest a common word that looks similar.
- **Accounts**: sign up, log in, and post your own messages (passwords are stored hashed).

## How it's built

| Layer | Tools |
| --- | --- |
| Web | Python, Flask, SQLAlchemy, Gunicorn, Nginx |
| Database | PostgreSQL with the RUM, pg_trgm, and PostGIS extensions |
| Infrastructure | Docker Compose, GitHub Actions CI |
| Live demo | Vercel (Flask) and Neon (hosted PostgreSQL 17) |

## Database design

The schema is in [`services/postgres/schema.sql`](services/postgres/schema.sql). Each route has an index built for its query:

| Route | Query | Index |
| --- | --- | --- |
| `/` (home) | newest tweets first | B-tree on `(created_at DESC NULLS LAST, id_tweets DESC)`, so the feed is read in index order with no sort |
| `/search` | full-text match ranked by relevance | **RUM** index on `to_tsvector('english', text)`, which can return results already ordered by rank (a plain GIN index can't) |
| `/search` suggestions | find similar words | **GIN trigram** (`pg_trgm`) index on a table of common search words |
| author lookups | join tweets to users | primary keys on `users` and `tweets` |

The suggestion word list is precomputed from the tweets with [`refresh_search_words.sql`](services/postgres/refresh_search_words.sql), so the app never scans all tweets to make a suggestion.

## Run it locally

Configure `.env.dev` locally (copy `example.env`). The development database uses the existing `pg_normalized_batch` data directory from the Twitter indexes assignment.

    docker compose up -d --build
    curl -I http://localhost:1135/
    ./test.sh

The application runs on port **1135**. The development database already contains the large `users` and `tweets` tables; do not initialize its schema again.

## Fresh database and production

A new database automatically loads `services/postgres/schema.sql` on its first startup. The tweet archives and database data are not stored in GitHub. Use `load_data.sh` to import tweet ZIP files into the database selected by the Compose configuration. Populate `search_words` with `services/postgres/refresh_search_words.sql` to enable spelling suggestions.

Production uses `docker-compose.prod.yml` with PostgreSQL, Gunicorn, and Nginx. Configure `.env.prod` and `.env.prod.db` locally before starting it. Development and production both use port 1135, so stop the development web service before starting production:

    docker compose stop web
    docker compose -f docker-compose.prod.yml up -d --build

Do not use `down -v`: removing volumes can delete the database.

## Live demo deployment

The demo deploys `services/web` to Vercel (entrypoint `services/web/app.py`) with two environment variables, `DATABASE_URL` and `SECRET_KEY`. The database is a Neon PostgreSQL 17 project loaded with `schema.sql` and a 200,000-tweet sample exported from the full database.
