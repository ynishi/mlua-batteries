# Changelog

All notable changes to `mlua-batteries` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.7.3] - 2026-09-21

### Fixed
- `argparse`: an option that takes a value now takes the next argv
  element whatever its first character, so `--order-by -stats.pass_rate`
  parses the same as `--order-by=-stats.pass_rate` instead of raising
  "--order-by expects a value" — the `-field` = descending spelling was
  unusable in its spaced form. This is the POSIX `getopt(3)` / Go `flag`
  rule; clap 4's stricter default was not copied, because the `=` form
  already bypassed the check it makes. `--` still ends option parsing,
  booleans still take no value, and `expects a value` is raised only
  when the option is the last token. A hyphen-leading token given to an
  `integer` / `number` flag reaches the converter, so `--port -x`
  reports `--port expects an integer, got "-x"` rather than a missing
  value (`--port -1` is unchanged). Reported in ynishi/htl#270.

## [0.7.2] - 2026-09-12

Declarations only; no Lua or Rust API change.

### Fixed
- Optional trailing arguments are declared `name?: T`. Under htl 0.4 the
  un-annotated form was required-arity, so `pretty.dump(v)`,
  `string.pad_start(s, n)` / `pad_end` / `truncate`, `log.*(msg)`,
  `http.post(url, body)`, `proc.pipeline(stages)`, `watch.start(root)` /
  `history` / `restore`, `task.spawn(fn)` / `Scope:spawn` / `with_timeout`
  failed with "wrong number of arguments" although the Rust side accepts
  them.
- `task.spawn`, `Scope:spawn`, `task.scope`, `task.with_timeout`: a nested
  `function(): any` followed by another parameter was parsed as a
  multi-value return, so the declared arity was wrong; the function types
  are parenthesised.

### Added
- htl markers: `---@struct` / `---@optional` on the records a caller builds
  (`http.Request`, `llm.Request` / `Message` / `ContentPart`, `proc.Stage` /
  `FileRef`, `argparse.Positional`) — a literal missing a required field is
  a `struct-fields` lint; `---@nilable` on the functions that may return
  nil (`path.parent` / `filename` / `stem` / `ext`, `env.get` / `home`,
  `regex.find` / `captures`) — a comment to today's htl, reserved for its
  planned lint.
- `[package.metadata.htl] dts` lists the files one by one (works with an
  htl that reads literal paths only); a test keeps the list equal to the
  directory.
- `tests/dts_drift.rs` runs the consumer-shaped probe under `htl check
  --strict` and checks the `struct-fields` lint fires once per missing
  field (when htl is installed).

## [0.7.1] - 2026-09-12

### Fixed
- `json.d.tl`: `decode` and `read_file` were declared only as
  `function<T>(string): T`, and a generic does not resolve through `pcall`
  — `pcall(json.decode, s)` and a bare `json.decode(s)` failed the check
  with "cannot infer declaration type", which matters because every
  function raises and a consumer wraps it. Both are now declared twice
  (`any` and `<T>`), so those shapes check and an annotated call still
  gets its type. The header comment shows the `pcall` forms. The `htl
  check` test now exercises consumer-shaped calls, not just `require`.

## [0.7.0] - 2026-09-11

### Added
- Teal / htl support. `preload_all(lua, prefix)` / `preload_all_with`
  register every enabled module in `package.preload` as `<prefix>.<name>`
  plus the namespace under `<prefix>`, without touching a global (`task` is
  included when its feature is on). `PRELOAD_PREFIX` (`"mlua_batteries"`) is
  the name the shipped declarations use; `std` is deliberately not claimed
  so a host can compose its own namespace.
- `dts` module: the `.d.tl` declaration for every module, embedded from
  `types/mlua_batteries/`, feature-gated like `module_entries()`.
  `dts::write_to(dir, prefix)` writes the enabled ones plus a generated
  `init.d.tl` under the chosen prefix; `dts::entries()` / `init_source`
  expose the pieces. `[package.metadata.htl] dts` in `Cargo.toml` lists the
  files for tooling. `tests/dts_drift.rs` keeps the declarations honest
  (record fields vs module keys both ways, `htl check` when installed).
- `json.null` (the encoder's null sentinel, so a script can emit an explicit
  `null`) and `json.is_null`. `json.decode` still lowers `null` to `nil`.
- `json::json_to_lua` / `json::lua_to_json` (the nil-lowering converters
  behind `decode` / `encode`) are public, with `json::DEFAULT_MAX_DEPTH`,
  so a host bridge converts exactly like the module.
- `std.pretty` (feature `pretty`, default): `pretty.dump(v, opts?)`, a
  deterministic table-constructor dump of any Lua value — sorted keys,
  `<function>` / `<cycle>` / `{...}` rather than errors, `__tostring`
  honoured, options `indent` / `depth` / `sort_keys`. Never raises.
- `std.argparse` (feature `argparse`, default): `parse(argv, spec)` and
  `usage(spec)`; typed flags with short / default / required / multiple,
  typed positionals with a trailing `rest`, `--`, `--no-flag`, bundled
  shorts, `allow_unknown`. Raises with an `argparse:` prefix.
- `task::module(lua)` builds the task table without a global; `register`
  is unchanged.

### Changed
- Default features gain `pretty` and `argparse` (both std-only, no new
  dependencies).

## [0.6.0] - 2026-09-05

### Changed
- **Breaking**: `mlua` dependency bumped from `0.11` to `0.12` in all three
  workspace crates (`mlua-batteries`, `mlua-batteries-sqlite`,
  `mlua-batteries-sqlite-isle`).  `mlua` types appear in the public API, so
  consumers must move to `mlua 0.12` as well.
- MSRV raised from 1.77 to 1.88 (required by `mlua 0.12`).
- Source adjustments for `mlua 0.12`: `mlua::String` is now `mlua::LuaString`
  (`fs::write_binary`, async override, one test); `ThreadStatus` moved to
  `mlua::thread::ThreadStatus`; the coroutine driver handles the new
  `ThreadStatus::Normal` variant (treated like `Running`: unreachable after
  `resume()` returns).

### Removed
- **Breaking**: the `schema` feature, the `std.schema` module and the
  `schema-bridge` dependency.  The module registered Rust-derived schemas
  into one Lua VM's registry and validated through `std.validate`; the
  supported path is now `schema-bridge-lshape`, which emits an lshape
  `types.lua` from the same `Schema` IR and validates with `lshape` on the
  Lua side, with no Rust-side registration and no `mlua` coupling.
  Dropping it also removes the last `mlua ^0.11` edge from the dependency
  graph (`schema-bridge-core 0.4.0`), which would otherwise conflict with
  `mlua 0.12` on `mlua-sys`'s `links = "lua"` at resolution time.

## [0.5.1] - 2026-09-04

### Added

- `async_overrides` — an opt-in layer that replaces the blocking entries of
  an already-registered namespace with async ones, so a script running under
  `std.task` no longer parks the VM thread (and every sibling task with it)
  on a sleep, a subprocess, an HTTP call or a file read.

  ```rust,ignore
  mlua_batteries::register_all(&lua, "std")?;
  mlua_batteries::task::register(&lua)?;
  mlua_batteries::async_overrides::register_by_name(&lua, "std")?;
  ```

  Overridden: `std.time.sleep`, `std.proc.pipeline`, `std.http.get` /
  `.post` / `.request`, and all 14 `std.fs.*` functions (13 on non-unix;
  `symlink` is unix-only). Lua-side names, arguments, return values and
  error messages are unchanged — argument parsing, policy checks and
  result-table construction still run on the VM thread, and only the bulk
  blocking work moves (`tokio::time::sleep` for `time.sleep`,
  `tokio::task::spawn_blocking` for the rest; policy resolution, including
  the `max_read_bytes` size stat, stays on the VM thread). Both paths
  share the same helpers, so the sync and async behaviour cannot drift
  apart. Only modules whose feature is enabled and whose table is present
  in the namespace are touched.

  It lives behind the existing `task` feature and carries the same runtime
  contract: a tokio current-thread runtime driving a `LocalSet`. The
  overridden functions are async, so they run under `call_async` /
  `eval_async`; a function passed to `std.time.measure` (which calls it
  synchronously) must not use an overridden entry.

  `std.time.sleep` races the enclosing scope's cancel token exactly like
  `std.task.sleep` and raises `"task cancelled"`. The `spawn_blocking`
  overrides do not interrupt work already on the blocking pool: **cancelling
  the enclosing task cannot abort a running `proc.pipeline`** — it runs to
  completion or to its own `timeout_secs`, and the caller simply stops
  waiting. Aborting a live pipeline needs a native `tokio::process`
  implementation, which is left for a later change. The same applies to an
  in-flight HTTP request or file read.

## [0.5.0] - 2026-09-04

### Removed

- **BREAKING** — `std.sql` / `std.kv` (the `sql` / `kv` features, the `sql`,
  `kv` and `sqlite_backend` modules, and the `sqlite-bundled` feature) moved
  to the new [`mlua-batteries-sqlite`](https://crates.io/crates/mlua-batteries-sqlite)
  crate, kept in this repo under `crates/mlua-batteries-sqlite`. The Lua-side
  API and the host wiring are unchanged from 0.4.0 — only the crate and the
  module path move:

  ```toml
  mlua-batteries = { version = "0.5", features = ["task"] }
  mlua-batteries-sqlite = "0.5"
  ```

  ```rust,ignore
  // 0.4.0
  mlua_batteries::sql::register(&lua, isle.clone())?;
  mlua_batteries::kv::register(&lua, isle).await?;
  // 0.5.0
  mlua_batteries_sqlite::sql::register(&lua, isle.clone())?;
  mlua_batteries_sqlite::kv::register(&lua, isle).await?;
  ```

  The reason is the SQLite stack, not the code. `libsqlite3-sys` declares
  `links = "sqlite3"`, so a build graph holds exactly one of its major
  versions and cargo enforces that during dependency *resolution* — no crate
  can offer several clusters behind mutually exclusive features, so serving
  more than one cluster requires more than one published version line. That
  constraint now sits on the bridge crate, leaving this crate's version line
  free for its own features and leaving consumers who do not need SQLite free
  of a C library.

### Added

- `json::json_to_lua_preserving_null` / `json::lua_to_json_preserving_null`:
  the NULL-preserving converters, previously private to the `sql` module.
  They keep JSON `null` as the `LightUserData(null_ptr)` sentinel (Lua sees
  `std.sql.null`) instead of lowering it to `nil`, so a value survives a
  round trip through a table.
- `json::array_metatable` / `json::wants_empty_array` are now public, and
  `json::PRESERVING_NULL_MAX_DEPTH` names the converters' nesting limit.
  Bridges outside this crate need them to tag empty arrays with the *same*
  metatable instance `std.json` uses — that shared instance is what makes an
  empty array survive `kv.set` / `kv.get` as `[]` rather than `{}`.

### Changed

- The repo is now a cargo workspace: `mlua-batteries` stays at the root and
  `crates/mlua-batteries-sqlite` joins it as a member. Identity metadata
  (license, authors, repository, homepage, edition, MSRV) moved to
  `[workspace.package]` and is inherited by both.

## [0.4.0] - 2026-09-04

Current track: `rusqlite 0.37` / `libsqlite3-sys 0.35`.

### Changed

- **BREAKING** — `std.sql` / `std.kv` are now built on
  [`rusqlite-isle`](https://crates.io/crates/rusqlite-isle) instead of a
  hand-rolled `Arc<Mutex<Connection>>` + `spawn_blocking` + `InterruptHandle`
  arrangement. The Lua-side API (`std.sql.query` / `exec` / `null`,
  `std.kv.get` / `set` / `delete` / `list`) is unchanged; what changes is how
  a host wires the bridges:
  - `sql::register(lua, conn, interrupt)` → `sql::register(lua, isle)`, where
    `isle` is an `AsyncIsle` clone. Same for `register_with`.
  - `kv::register` / `kv::register_with` are now **`async`** — the `__kv`
    table is created through the isle before `std.kv` is exposed. Hosts that
    prefer to do it at open time can call the new public
    `kv::init_schema` from the isle's `init` closure.
  - The host now owns an `AsyncIsle` + `AsyncIsleDriver` (the driver shuts the
    connection thread down) instead of a `Connection` and its
    `InterruptHandle`. File path, `busy_timeout` and `journal_mode` remain
    host-side concerns, applied in the isle's `init` closure or through
    `AsyncIsleBuilder::wal`.
  - Cancellation semantics are preserved: jobs are submitted with
    `spawn_call`, whose task cancels on drop, so an enclosing `task.scope` /
    `task.with_timeout` firing — or the `SqlConfig` query timeout elapsing —
    still interrupts the running statement. `SqlConfig` itself is unchanged.
  - `std.kv` writes (`set` / `delete`) now run inside a `BEGIN IMMEDIATE`
    transaction, taking the write lock up front instead of risking the
    timeout-bypassing deferred upgrade under cross-process contention.
- **BREAKING** — the `sql` feature no longer pulls a bare `rusqlite`
  dependency of its own choosing; it pulls the `rusqlite-isle` minor and the
  matching `rusqlite` cluster for this release line's track (see below).

### Added

- `sqlite_backend` module: re-exports the active `rusqlite` and
  `rusqlite_isle`, so hosts can name the bridge's exact versions
  (`mlua_batteries::sqlite_backend::rusqlite_isle::AsyncIsle`) without
  declaring a second dependency that could drift onto another cluster.
- `sqlite-bundled` feature, **enabled by default**, forwarding to
  `rusqlite/bundled`. Opt out with `default-features = false` to link the
  system SQLite. It is a weak (`dep?/`) forward, so it is inert unless `sql`
  is enabled.

### Notes

- **SQLite version tracks.** `libsqlite3-sys` declares `links = "sqlite3"`,
  and cargo rejects a manifest that names two rusqlite clusters as optional
  dependencies even when only one is activated — the check happens during
  dependency resolution, not after feature activation. Serving several
  clusters therefore requires separate published versions, as `rusqlite-isle`
  does; it cannot be done with mutually exclusive features inside one
  version. This line (`0.4`) tracks `rusqlite 0.37`.

## [0.3.1] - 2026-09-03

### Added
- `std.proc`: typed pipeline spawn (feature `proc`).
- `std.watch`: versioning file watcher (feature `watch`).
- `std.fs.rename(src, dst)`: atomic rename via POSIX `rename(2)` (feature `fs`).
- `std.fs.symlink(target, linkpath)`: create a POSIX symlink via `symlink(2)`; dangling targets are allowed (feature `fs`, Unix only).
- `json.encode` honours the `dkjson`-style `__jsontype` metatable tag on
  **empty** tables: `setmetatable({}, {__jsontype = "array"})` encodes as
  `[]`, and `__jsontype = "object"` states the default (`{}`) explicitly.
  An empty table carrying the metatable mlua's serde bridge attaches to
  sequences (single entry `__metatable = false`) also encodes as `[]`.
  Tables with contents are classified by their contents as before — the tag
  cannot turn a map into an array or vice versa.
- `json.array()`: returns a fresh empty table tagged as a JSON array, so
  scripts can produce `[]` without writing the `setmetatable` boilerplate.
- The same tag is honoured by the NULL-preserving converters behind
  `std.sql` / `std.kv`, sharing the metatable instance with `std.json`, so a
  value stored with `kv.set` and read back with `kv.get` keeps its empty
  arrays instead of turning them into `{}` (features `sql` / `kv`).  SQL NULL
  handling (`std.sql.null`) is unchanged.
- The list-shaped returns of those bridges are tagged when empty for the same
  reason: a zero-row `sql.query` result and an empty `kv.list` result now
  encode as `[]`.  Non-empty results are returned untagged, as before.

### Changed
- `json.decode("[]")` now returns an empty table carrying the shared
  `{__jsontype = "array"}` metatable (previously a bare table), closing the
  round-trip: `json.encode(json.decode("[]")) == "[]"` where it used to
  produce `"{}"`.  This applies to empty arrays at any nesting depth.
  The metatable is unprotected and carries no `__index` / `__newindex`, so
  decoded values keep behaving like plain tables; code that asserts
  `getmetatable(decoded) == nil` for an empty array is affected.
  Non-empty arrays are returned untagged, as before.
- `kv.get` likewise returns tagged tables for empty arrays stored in the
  value, and `sql.query` / `kv.list` return a tagged table when the result is
  empty; the same `getmetatable(...) == nil` caveat applies there.

## [0.3.0] - 2026-04-17

### Added
- `std.task`: Structured async task primitives for Lua scripts (feature `task`).
  Requires a `tokio` current-thread runtime driving a `LocalSet` (mlua-isle's
  `AsyncIsle` satisfies this).
  - `spawn`, `scope`, `with_timeout`, `sleep`, `yield`, `checkpoint`,
    `cancel_token`, `current`.
  - `Scope`, `Handle`, `CancelToken` userdata.
  - Cooperative + level-triggered cancellation (Trio model) at every
    `std.task.*` suspension point, including the `coroutine` driver.
  - 3-stage graceful abort in `with_timeout` (deadline → drain under
    `grace_ms` → hard-abort via tokio `AbortHandle`).
  - `TaskConfig` for host-tunable defaults (`default_driver`, `grace_ms`);
    no env-var reads inside the crate.
- `std.sql`: SQLite bridge built on `rusqlite` + `tokio::task::spawn_blocking`
  (feature `sql`, implies `task` + `json`).
  - `query(sql, params?) -> rows`, `exec(sql, params?) -> {affected, last_id}`,
    `std.sql.null` sentinel for SQL NULL.
  - Host owns the `rusqlite::Connection` and `InterruptHandle`; on cancel the
    crate calls `sqlite3_interrupt` so the blocking thread returns promptly.
  - Per-query timeout via `SqlConfig::query_timeout`; integrates with the
    enclosing `task.scope` / `task.with_timeout` cancel token.
- `std.kv`: SQLite-backed key-value store (feature `kv`, implies `sql`).
  - `get` / `set` / `delete` / `list` scoped by namespace.
  - Per-key updates (no whole-namespace rewrite); durability + atomicity via
    SQLite WAL; cross-process writes arbitrated by `busy_timeout`.
  - Shares `SqlConfig` (timeout + cancel) with `std.sql`; host supplies a
    dedicated `Connection` for KV scratch state.

## [0.2.2] - 2026-04-14

### Fixed
- `json.encode` now accepts `mlua::Value::NULL` (the `LightUserData(null_ptr)`
  sentinel produced by `mlua::serde::LuaSerdeExt::to_value`) and maps it to
  JSON `null`.  Previously any value produced via mlua's serde bridge that
  contained a JSON null — e.g. tool schemas fetched over MCP — would fail
  with `unsupported type for JSON conversion` on re-encode.
  Non-null `LightUserData` still errors (guardrail against silently
  serializing arbitrary pointers).
  ([#1](https://github.com/ynishi/mlua-batteries/issues/1))

## [0.2.1] - 2026-03-06

### Added
- `fs.read_binary` / `fs.write_binary` for raw byte I/O.
- `max_read_bytes` config guard on `fs.read` and `fs.read_binary`
  to bound memory usage on hostile or oversized inputs.

## [0.2.0] - 2026-03-05

### Added
- New modules: `string`, `regex`, `validate`, `log`, `uuid`, `base64`, `schema`.
  Covers common Lua scripting needs beyond the 0.1 core (fs/json/env/path/time).

## [0.1.2] - 2026-02-25

### Changed
- Metadata-only release (no functional changes).

## [0.1.1] - 2026-02-24

### Added
- README with module overview, sandboxing guide, and LLM usage notes.
- Contributing section.
- `readme` field in `Cargo.toml` for crates.io rendering.

## [0.1.0] - 2026-02-24

### Added
- Initial release.
- Modules:
  - `json`: encode/decode/read_file/write_file with depth limits.
  - `env`: safe overlay pattern (no `unsafe set_var`).
  - `path`: pure-computation path utilities.
  - `time`: `now` / `millis` / `sleep` / `measure` with configurable limits.
  - `fs`: full filesystem ops with glob/walk support.
  - `http`: `GET`/`POST`/`request` via `ureq` 3.
  - `llm`: multi-provider chat completion (OpenAI / Anthropic / Ollama).
  - `hash`: SHA-256 string and streaming file hashing.
  - `sandbox`: capability-based filesystem sandbox via `cap-std`.
- Policy system with trait-based access control:
  `PathPolicy`, `HttpPolicy`, `EnvPolicy`, `LlmPolicy`.

[Unreleased]: https://github.com/ynishi/mlua-batteries/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/ynishi/mlua-batteries/compare/v0.2.2...v0.3.0
[0.2.2]: https://github.com/ynishi/mlua-batteries/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/ynishi/mlua-batteries/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/ynishi/mlua-batteries/compare/v0.1.2...v0.2.0
[0.1.2]: https://github.com/ynishi/mlua-batteries/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/ynishi/mlua-batteries/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/ynishi/mlua-batteries/releases/tag/v0.1.0
