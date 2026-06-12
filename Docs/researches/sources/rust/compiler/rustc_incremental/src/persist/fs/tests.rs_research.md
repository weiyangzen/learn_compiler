# Research: sources/rust/compiler/rustc_incremental/src/persist/fs/tests.rs

## Purpose

`persist/fs/tests.rs` contains unit tests for pure helper logic in `persist/fs.rs`. The tests focus on deterministic garbage-collection selection, timestamp serialization, and previous-session source directory discovery.

## Important APIs/data structures

The tests import `super::*`, so they directly exercise private helpers:

- `all_except_most_recent`
- `timestamp_to_string`
- `string_to_timestamp`
- `find_source_directory_in_iter`

They use `UnordMap`, `PathBuf`, `UNIX_EPOCH`, and `Duration`, with `Option<flock::Lock>` values set to `None` because the tests do not need real filesystem locks.

## Control flow

`test_all_except_most_recent` constructs five deletion candidates with ascending timestamps, asserts that the helper returns every path except the timestamp-5 candidate, and checks that an empty input remains empty.

`test_timestamp_serialization` creates 1,000 deterministic `SystemTime` values after the Unix epoch, converts each to the base-N timestamp string used by session directory names, and asserts that parsing returns the original time.

`test_find_source_directory_in_iter` passes synthetic directory paths and verifies that the newest finalized session directory is selected, `-working` directories are ignored, empty inputs return `None`, and all-working inputs return `None`.

## Dependencies

The tests depend on helper functions and types from `fs.rs`, especially deterministic collection sorting through `into_sorted_stable_ord`. They do not touch real incremental directories, session objects, lock files, or the filesystem.

## Integration points

These tests provide low-cost validation for the helper logic used by `garbage_collect_session_directories` and `prepare_session_directory`. They are compiled as part of the `rustc_incremental` crate's test build because `fs.rs` declares `#[cfg(test)] mod tests;`.

## Risks

The tests cover pure helpers but not concurrent locking, hard-link/copy behavior, canonicalization, retrying renames, or actual directory deletion. They also use synthetic timestamp strings like `3234`, so they validate ordering and filtering more than full real directory generation.

Because they import private items, refactoring helper names or signatures will require coordinated test updates.

## Test/build signals

Passing tests show that finalized session selection prefers the newest timestamp, garbage collection candidate filtering retains the most recent finalized directory, and timestamp encoding round-trips for representative values. Broader filesystem behavior still depends on integration tests or real incremental compiler runs.
