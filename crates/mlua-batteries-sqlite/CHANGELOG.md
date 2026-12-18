# Changelog

All notable changes to `mlua-batteries-sqlite` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.9.0] - 2026-12-18

Current track: `rusqlite 0.43` / `libsqlite3-sys 0.40`.

New track only. The Rust API, the Lua API and the feature set are unchanged
from 0.8.1.

### Changed

- `rusqlite` dependency from `0.40` to `0.43`, which brings `libsqlite3-sys`
  from `0.38` to `0.40`. Every rusqlite-dependent crate in one
  build graph has to move at once, because `libsqlite3-sys` declares
  `links = "sqlite3"`.
- `mlua-batteries-sqlite` 0.9.0 and `mlua-batteries-sqlite-isle` 0.8.0 sit on
  the same rusqlite 0.43 cluster, so a host may link both.
- **The MSRV of this crate is 1.89**, which `rusqlite` 0.43 declares.
  `mlua-batteries` itself stays at 1.88.

### Security

- **The bundled SQLite is no longer one affected by RUSTSEC-2026-0459**
  (CVE-2026-119375): opening a database together with a `-wal` file of a
  different page size could return uninitialized page-cache memory. It is
  fixed in 3.54.0; the 0.40 track bundles 3.53.2 and the 0.43 track bundles
  3.54.1. Hosts staying on an older line should link a system SQLite of 3.54.0
  or newer with `default-features = false`.

## [0.8.1] - 2026-09-11

### Changed
- Depends on `mlua-batteries 0.7` (was `0.6`). No change to this crate's
  own API; the bump follows the facade's minor so the two resolve together.

## [0.8.0] - 2026-09-11

Current track: `rusqlite 0.40` / `libsqlite3-sys 0.38`.

New track only. The Rust API, the Lua API and the feature set are unchanged
from 0.7.0; no source file moved.

### Changed

- `rusqlite` dependency from `0.37` to `0.40`, which brings
  `libsqlite3-sys` from `0.35` to `0.38`. The two move together: `libsqlite3-sys`
  declares `links = "sqlite3"`, so one build graph holds exactly one of its
  major versions and the rusqlite line picks it. Hosts that link
  `mlua-batteries-sqlite` alongside other rusqlite-dependent crates have to
  move all of them onto the 0.40 cluster at once.
- `mlua-batteries-sqlite` 0.8.0 and `mlua-batteries-sqlite-isle` 0.7.0 sit on
  the same rusqlite 0.40 cluster, so a host may link both.
- MSRV stays at 1.88. `rusqlite 0.40` pulls `hashlink 0.12` / `hashbrown 0.17`,
  which declare 1.85 — below the workspace floor, so nothing moves.

### Security

- **The bundled SQLite is no longer one affected by the WAL-reset corruption
  bug.** Two connections on one WAL-mode database — separate threads or
  separate processes — writing or checkpointing at the same instant can leave
  the file corrupt. Every SQLite from 3.7.0 through 3.51.2 has the bug; it is
  fixed in 3.51.3. The 0.37 track bundles 3.50.2 and the 0.40 track bundles
  3.53.2. Hosts staying on `0.7` should link a system SQLite of 3.51.3 or
  newer with `default-features = false`.

## [0.7.0] - 2026-09-05

Current track: `rusqlite 0.37` / `libsqlite3-sys 0.35`.

### Changed
- **Breaking**: `mlua` bumped from `0.11` to `0.12`; depends on
  `mlua-batteries 0.6`.  `mlua` types cross this crate's API, so consumers
  must move to `mlua 0.12` together.  No source changes were needed.
- MSRV raised from 1.77 to 1.88 (required by `mlua 0.12`).

## [0.6.0] - 2026-09-04

Current track: `rusqlite 0.37` / `libsqlite3-sys 0.35`.

### Changed

- **BREAKING** — `std.sql` / `std.kv` are back on the execution model they
  had in `mlua-batteries` 0.3.x: a host-owned `rusqlite::Connection` shared
  through `Arc<Mutex<_>>`, statements run inside
  `tokio::task::spawn_blocking`, and cancellation via the host's
  `InterruptHandle`. The `rusqlite-isle` rewrite (0.5.0, inherited from
  `mlua-batteries` 0.4.0) is dropped; it put a second thread-confined actor
  under the Lua VM's own runtime and tied this crate's version line to the
  isle's. The Lua-side API is unchanged; the host wiring reverts:
  - `sql::register(lua, isle)` → `sql::register(lua, conn, interrupt)`, with
    `conn: Arc<Mutex<Connection>>` and `interrupt: Arc<InterruptHandle>`.
    Same for `register_with`.
  - `kv::register` / `kv::register_with` are **synchronous** again; the
    `__kv` table is created on the supplied connection at registration.
    `kv::init_schema` stays public and now takes `&Connection`, for hosts
    that prefer to own schema setup right after opening the connection.
  - `std.kv` writes run as plain statements again (the 0.5.0
    `BEGIN IMMEDIATE` wrapper went with the isle).
- The `rusqlite_isle` re-export is gone. `rusqlite` is still re-exported so
  hosts can name the bridge's exact version without a second dependency.
- This crate sits on one rusqlite cluster, decided by its single `rusqlite`
  dependency line; see the README table.

### Removed

- `rusqlite-isle` dependency.

## [0.5.0] - 2026-09-04

Current track: `rusqlite-isle 0.5` / `rusqlite 0.37` / `libsqlite3-sys 0.35`.

First release. The `std.sql` / `std.kv` bridges were `mlua-batteries`'
`sql` / `kv` features up to that crate's 0.4.0 and move here unchanged in
behaviour; only the crate and the module path differ:

```rust,ignore
// mlua-batteries 0.4.0
mlua_batteries::sql::register(&lua, isle.clone())?;
mlua_batteries::kv::register(&lua, isle).await?;
// mlua-batteries-sqlite 0.5.0
mlua_batteries_sqlite::sql::register(&lua, isle.clone())?;
mlua_batteries_sqlite::kv::register(&lua, isle).await?;
```

### Added

- `std.sql`: `query` / `exec` / `null`, running on the connection thread of a
  host-supplied `rusqlite_isle::AsyncIsle`.
- `std.kv`: namespace-scoped key-value store over a `__kv` table, with
  `get` / `set` / `delete` / `list`. Writes run inside `BEGIN IMMEDIATE`.
  `kv::register` is `async`; `kv::init_schema` is public for hosts that
  prefer to create the table in the isle's `init` closure.
- `rusqlite` / `rusqlite_isle` re-exports, so hosts can name the exact
  versions this crate is built against without a second dependency that could
  drift onto another `libsqlite3-sys` cluster.
- `sqlite-bundled` feature, **enabled by default**, forwarding to
  `rusqlite/bundled`; opt out with `default-features = false` to link the
  system SQLite.

### Notes

- **Version tracks.** `libsqlite3-sys` declares `links = "sqlite3"`, and cargo
  rejects a manifest naming two rusqlite clusters as optional dependencies
  even when only one is activated — the check runs during dependency
  resolution, not after feature activation. Serving several clusters
  therefore requires separate published version lines: `0.5` = rusqlite
  0.37, and lower lines are available for the 0.32 / 0.31 clusters when a
  consumer needs them.
- The version starts at 0.5.0 rather than 0.1.0 so the first line matches
  the `rusqlite-isle 0.5` cluster it was built against.
