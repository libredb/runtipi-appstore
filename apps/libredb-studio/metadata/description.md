# LibreDB Studio

Self-hosted browser based SQL IDE for more than 40 database engines.

LibreDB Studio is an open source database editor under the MIT licence that you
run on your own server and use from a browser. There is no desktop client: the
server runs in a container and the interface is the browser, so the tool sits
inside the same network as your databases and a database never has to be exposed
to the internet.

## Engines

It connects to more than forty database engines, among them PostgreSQL, MySQL,
MariaDB, Oracle, SQL Server, SQLite, DuckDB, MongoDB, Redis, ClickHouse,
Elasticsearch, Cassandra and Kafka, and to products that speak one of their
protocols. What works on each engine, and which ones are read only, is in the
[list of engines](https://github.com/libredb/libredb-studio/blob/main/docs/DATABASE_PROVIDERS.md).

## Features

- SQL editor with completion, history and saved queries
- Charts and a pivot view over the result grid, without leaving the tab
- Masking for columns the app reads as personal data, until you unmask them
- Object browser for schemas, tables, indexes, keys and views
- ER diagrams and schema comparison between two databases
- EXPLAIN plan trees with cost and row estimates
- Monitoring: sessions, slow queries and server statistics where the engine
  publishes them
- Query audit log of who ran what and when
- OIDC single sign on and role based access control
- An optional read only agent that drafts SQL, reads the results and cites them,
  using Gemini, OpenAI or a local Ollama model so data stays on your network

## First login

Runtipi asks for an admin password when you install the app, and passes it to the
container as ADMIN_PASSWORD. Pick one you will remember: it is the password for the
only account that exists at that point.

Sign in with:

- Email: `admin@libredb.org`
- Password: the admin password you set during install

Then add a database connection. Point it at a database that is already reachable
from your server, for example another Runtipi app on the same network. The database
itself never needs to be exposed to the internet.

Your connections, saved queries and audit log live in the app's data folder, so they
survive restarts and updates.

## Updating from 0.18.2

- Back up the app's data folder first. Studio 2.x stores saved passwords in a form
  that 0.18.2 cannot read.
- Until 0.18.2 this app kept connections and saved queries in your browser. Sign in
  once with that browser after the update, and Studio moves them to the data folder.
- From this version on, Studio keeps the admin password in the data folder. A new
  value in the install form no longer changes it.

## Plain HTTP

Runtipi opens the app at `http://<server>:8547`, where a browser refuses a login
cookie that is marked secure. The app therefore sets `AUTH_COOKIE_SECURE=false`.
Keep that address inside a network you trust.

## Links

<https://libredb.org>

<https://github.com/libredb/libredb-studio>

<https://hub.docker.com/r/libredb/libredb-studio>
