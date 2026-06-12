# Research: sources/rust/compiler/rustc_incremental/src/persist/fs.rs

## Purpose

`persist/fs.rs` manages the filesystem layout and lifecycle of incremental compilation cache directories. It implements a copy-on-write session directory protocol: create a private `-working` directory, copy or hard-link artifacts from the newest finalized session, compile using the private directory, and publish it by renaming it with the crate SVH when compilation succeeds.

It also performs garbage collection of old, invalid, and abandoned session directories using lock files to coordinate concurrent compiler processes.

## Important APIs/data structures

- Path constants: `DEP_GRAPH_FILENAME`, `STAGING_DEP_GRAPH_FILENAME`, `WORK_PRODUCTS_FILENAME`, and `QUERY_CACHE_FILENAME`.
- Public path helpers: `in_incr_comp_dir_sess` and `in_incr_comp_dir`.
- Crate-visible path helpers: `dep_graph_path`, `staging_dep_graph_path`, `work_products_path`, and `query_cache_path`.
- `prepare_session_directory(sess, crate_name, stable_crate_id)` creates and locks the current session directory and copies previous cache contents if possible.
- `finalize_session_directory(sess, svh)` publishes or invalidates the working directory.
- `delete_all_session_dir_contents(sess)` removes incompatible cache contents from the current session directory.
- `garbage_collect_session_directories(sess)` removes abandoned working directories and all but the newest finalized directory.
- Helper functions parse and generate session directory names and lock-file paths.

## Control flow

`prepare_session_directory` builds a crate-specific cache directory from crate name and stable crate ID, canonicalizes it, loops generating unique `s-{timestamp}-{random}-working` directory names, creates and locks the corresponding lock file, creates the session directory, and tries to copy files from the newest finalized source directory. Failed copies discard the partial directory and retry with another source. Success initializes the session with the locked directory.

`finalize_session_directory` returns immediately outside incremental mode. If compilation produced errors or delayed bugs, it deletes the working directory, deletes its lock file, and marks the session invalid. Otherwise it replaces the `working` suffix with the fixed-length SVH, retries renaming on Windows permission failures, finalizes the session lock state, and runs garbage collection.

`garbage_collect_session_directories` scans the crate directory, matches lock files to session directories, deletes orphaned old lock files, deletes directories without locks, skips the current session, locks candidates before deleting them, removes old working directories, and deletes all finalized candidates except the most recent.

## Dependencies

This file depends on `rustc_session::Session`, `StableCrateId`, `Svh`, base-N encoding helpers, `flock` locks, `rustc_fs_util::{link_or_copy, try_canonicalize}`, `rand` for directory uniqueness, deterministic collections, and diagnostics from `crate::errors`.

## Integration points

`persist/load.rs::setup_dep_graph` calls `prepare_session_directory` before loading artifacts and runs garbage collection afterward. Save-side code writes dep graph, query cache, and work-product files using the paths defined here. Public re-exports from `persist/mod.rs` and `lib.rs` expose session path helpers and finalization to other compiler components.

The lock-file protocol is the synchronization contract between concurrent rustc processes compiling the same crate.

## Risks

Correctness relies on filesystem locking and hard-link/copy semantics. Unsupported locking can make garbage collection unsafe, so lock creation failures are fatal with guidance. Hard-link failure falls back to copying and emits a warning. The file explicitly skips the current session during GC because some platform lock APIs cannot detect locks held by the same process.

Directory name parsing assumes the `s-{timestamp}-{random}-{state}` format with exactly three dashes. Timestamp-based GC uses a 10-second age threshold to avoid deleting newly created but not-yet-locked working directories.

## Test/build signals

Unit tests in `persist/fs/tests.rs` cover timestamp round trips, source directory selection, and keeping the most recent finalized directory. Runtime signals include `incremental_info` messages for linked/copied file counts, warnings for GC failures, and successful publication of session directories with SVH suffixes.
