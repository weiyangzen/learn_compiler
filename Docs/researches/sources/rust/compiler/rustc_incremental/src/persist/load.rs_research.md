# Research: sources/rust/compiler/rustc_incremental/src/persist/load.rs

## Purpose

`persist/load.rs` loads previous incremental compilation state and sets up the dependency graph for the current compiler session. It reads the previous dependency graph, reconciles saved work products, loads the query result cache, enforces incremental state assertions, and creates streaming output for the current session's dep graph.

## Important APIs/data structures

- `LoadResult` distinguishes successful load, out-of-date/missing data, and unexpected I/O errors.
- `load_dep_graph(sess)` reads `work-products.bin` and `dep-graph.bin`, validates command-line hash compatibility, and returns prior graph/work products if usable.
- `load_query_result_cache(sess)` returns `None` outside incremental mode and otherwise loads or creates an `OnDiskCache`.
- `maybe_assert_incr_state(sess, load_result)` implements `-Zassert-incr-state`.
- `setup_dep_graph(sess, crate_name, stable_crate_id)` is the main public entry point for dependency graph setup.
- `delete_dirty_work_product` removes work product files whose saved files are missing.

## Control flow

`setup_dep_graph` returns a disabled dep graph when incremental compilation is off. Otherwise it prepares the session directory, calls `load_dep_graph`, garbage-collects old session directories, checks `-Zassert-incr-state`, and handles the load result.

If data is out of date, it deletes all contents of the current session directory. If there was an I/O error, it warns and proceeds with default empty previous graph/work-product state. If loading succeeded, it reuses the returned graph and work products.

It then opens `dep-graph.part.bin` with a `FileEncoder`, writes the common incremental file header, encodes the current command-line dependency tracking hash, and creates a live `DepGraph` with previous state plus the streaming encoder.

`load_dep_graph` first attempts to load work products when a session dir exists, keeping only entries whose saved files still exist. It then opens `dep-graph.bin`, decodes and compares the previous command-line hash, and decodes `SerializedDepGraph`.

## Dependencies

This module depends on filesystem helpers from `persist::fs`, the generic file wrapper from `persist::file_format`, `SerializedWorkProduct` from `persist::data`, work-product deletion helpers, `rustc_middle::dep_graph`, `OnDiskCache`, rustc serialization encoders/decoders, `Session`, `StableCrateId`, and diagnostics from `crate::errors`.

## Integration points

`persist/mod.rs` and `lib.rs` re-export `setup_dep_graph` and `load_query_result_cache`. The created `DepGraph` participates in all query execution for the session and later save/finalization phases. `setup_dep_graph` must be called after enough session information exists to compute the crate cache path and before code starts relying on dep graph state.

The command-line dependency tracking hash is the compatibility boundary for reuse across invocations with different relevant options.

## Risks

The module must be conservative about cache reuse. Header mismatches and command-line hash mismatches discard data. Corrupt files warn and fall back to empty cache state. Work products are only reused when all saved files exist; otherwise the files are deleted to avoid stale partial reuse.

Failure to create the staging dep graph is fatal because continuing in incremental mode without streaming the current graph would leave the session in an untested inconsistent state.

## Test/build signals

Signals include successful reuse under `-Zassert-incr-state=loaded`, fatal diagnostics when assertions are violated, warnings for corrupt files or load I/O errors, and empty-cache fallback after version or command-line mismatches. Incremental tests that require deserialization use `loaded_from_disk` checks in `persist::clean`.
