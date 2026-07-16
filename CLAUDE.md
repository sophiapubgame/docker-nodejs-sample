# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A sample Node.js todo-list application for Docker's documentation. Express server with a swappable persistence layer (SQLite or Postgres) and a static React frontend.

## Commands

```bash
npm install              # Install dependencies
npm run dev              # Start dev server with nodemon on port 3000 (debugger on 9229)
npm test                 # Run all tests (Jest)
npx jest spec/routes/addItem.spec.js   # Run a single test file
npm run prettify         # Format all JS files with Prettier
```

Docker (multi-stage Dockerfile with `dev`, `prod`, and `test` targets):

```bash
docker build -t app --target prod .    # Production image
docker build --target test .           # Runs npm test during build
```

## Architecture

- `src/index.js` — Express entry point. Registers the four item routes, serves `src/static/` as static files, and wires graceful shutdown (SIGINT/SIGTERM) to the persistence teardown.
- `src/persistence/` — Swappable database layer. `index.js` picks Postgres when `POSTGRES_HOST` is set, otherwise SQLite (file at `/tmp/todo.db`, override with `SQLITE_DB_LOCATION`). Both `sqlite.js` and `postgres.js` export the same interface: `init`, `teardown`, `getItems`, `getItem`, `storeItem`, `updateItem`, `removeItem`. Changes to one backend usually need mirroring in the other.
- `src/routes/` — One file per route handler (`getItems`, `addItem`, `updateItem`, `deleteItem`), each exporting a single async `(req, res)` function that calls the persistence layer.
- `src/static/` — Frontend: a React app in `js/app.js` compiled in-browser by Babel (no build step); React/Bootstrap are vendored locally.
- `spec/` — Jest tests mirroring the `src/` layout. Route tests mock `src/persistence` entirely; the sqlite spec exercises the real SQLite backend.

Postgres config comes from `POSTGRES_HOST/USER/PASSWORD/DB` env vars, each also supporting a `*_FILE` variant for Docker secrets.

## CI

`.github/workflows/main.yml` runs on push to `main`: builds the Docker `test` target (which runs the tests), then builds and pushes the `prod` image to Docker Hub.

## Code style

Prettier is configured in `package.json`: 4-space indent, single quotes, semicolons, trailing commas. Run `npm run prettify` before committing.
