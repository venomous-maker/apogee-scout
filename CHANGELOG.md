# Changelog

Every release of apogee-scout, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.3.2 (2026-12-29)

- Uses the release of apogee-package made for grav 1.25.0 (it pinned the one before).

## 0.3.1 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.3.0 (2026-12-29)

Needs grav 1.24.0 or later.

- `DatabaseEngine` lets the database count the matches and cut the page when a search has
  no filters, instead of reading every match: `count()` takes about 60% less time on
  SQLite, a page about the same. Matches that rank the same come in a steady order (by
  id), so pages do not repeat or miss any.
- `DatabaseEngine` updates and deletes a batch with one `DELETE` per 500 documents, not one
  per document. On SQLite each of them reads the whole index, so importing a table took
  time in line with the square of its size.
- `MeilisearchEngine` no longer changes `wait` for every thread while it marks a field
  filterable.

## 0.2.5 (2026-12-15)

- Dependencies moved to their new releases: apogee-http-client 0.3.1. A POST that timed out over a reused
  connection could be sent twice; it no longer can.

## 0.2.4 (2026-12-15)

- Dependencies moved to their new releases: apogee-package 0.1.4.

## 0.2.3 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).
- Dependencies moved to their new releases: apogee-container 0.2.1, apogee-package 0.1.3, apogee-config 0.2.1, grav-orbit 0.3.2.

## 0.2.2 (2026-11-28)

### Fixes

- A Redis connection shared by several threads (the cache, session and queue-dashboard stores, used by a multi-threaded server or queue worker) no longer mixes up replies or stalls: every command is one locked round trip (grav-redis 0.2.2). Uses the new releases of apogee-package.

## 0.2.1 (2026-11-27)

### Fixes

- Database connections that the server dropped while idle (MySQL's `wait_timeout`, a restart, a proxy's idle limit) reconnect on their next use instead of failing with "server has gone away" (grav-db 0.2.1). Uses the new releases of apogee-package, grav-db, grav-orbit.

## 0.2.0 (2026-11-25)

Needs grav 1.12.0 or newer.

- `ScoutPackage`: the module connects itself to an apogee-framework app (apogee-package):
  its settings, wiring moved here from the framework.
- Its tables as a migration (`CreateScoutIndexTable`, run by `migrate`); the store's own
  table-making method uses the same definition.

### Dependencies

- Uses apogee-package 0.1.0, grav-orbit 0.3.0, apogee-http-client 0.2.0 (from their GitHub tags).

## 0.1.1 (2026-11-21)

- Laid out by `grav fmt` and tidied as grav 1.11's lints suggest (`isEmpty()`
  over `size() == 0`, compound assignments); no change in behaviour.

## 0.1.0 (2026-11-21)

The first release. Needs grav 1.10.1 or newer.

- `Scout`: search Orbit models (best first), filters, pages; indexes kept in
  step with saves and deletes; import, flush, syncing off; `Searchable` and
  `ConditionallySearchable`.
- Engines: memory, database (SQLite FTS5, PostgreSQL full-text search, MySQL
  FULLTEXT) and Meilisearch.
