# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

`claude-code-tutorial` — a SAP Cloud Application Programming (CAP) Node.js project (`@sap/cds` v9). It is currently a fresh scaffold: `db/`, `srv/`, and `app/` exist but are empty. There is no domain model or service implemented yet.

## Commands

- `cds watch` — run the app with live reload; recompiles CDS and restarts on file changes. Primary dev loop. Also available as a VS Code task (`Terminal > Run Task > cds watch`).
- `npm start` — production-style serve (`cds-serve`), no watch.
- `cds compile db/` or `cds compile srv/` — check that CDS models compile without starting the server.

There is no test or lint setup in this repo yet.

## Architecture (CAP conventions)

CAP splits an application into three layers by directory. When adding features, follow this separation:

- **`db/`** — domain model. Define entities and types in `.cds` files (e.g. `db/schema.cds`). Seed data goes in `db/data/<namespace>-<Entity>.csv`.
- **`srv/`** — service layer. Expose entities via service definitions in `.cds` files, and add custom logic in a matching `.js` handler file (same basename, e.g. `srv/cat-service.cds` + `srv/cat-service.js`). Handlers register on CAP events (`before`/`on`/`after` for `READ`/`CREATE`/`UPDATE`/`DELETE`).
- **`app/`** — UI frontends (Fiori/UI5).

Persistence in development is SQLite via `@cap-js/sqlite` (an in-memory DB is bootstrapped from the CDS model and CSV seed data on each `cds watch`). `*.sqlite` files are gitignored.

## Notes

- `ui5-lifecycle` is a dependency (a CLI by the same author for managing SAPUI5 app/runtime versions); it is not part of the CAP service code.
- `learn.md` is personal notes on Claude Code slash commands, not project documentation.
