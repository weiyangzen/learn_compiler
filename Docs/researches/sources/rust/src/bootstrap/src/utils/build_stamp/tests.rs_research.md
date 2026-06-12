# Research: sources/rust/src/bootstrap/src/utils/build_stamp/tests.rs

## Purpose
This file contains focused unit tests for `BuildStamp` path naming, prefix validation, content-based freshness checks, and removal.

## Important APIs and Data Structures
The tests directly use `BuildStamp::new`, `add_stamp`, `with_prefix`, `write`, `is_up_to_date`, and `remove`. `tempfile::TempDir` isolates filesystem state. `BuildStamp` internals are accessed from the child test module, including `path` and mutable `stamp`.

## Control Flow
Two panic tests assert that prefixes beginning or ending with `.` are rejected. `test_is_up_to_date` writes a stamp with one value, verifies it is current, mutates the in-memory expected value, verifies it becomes stale, then removes the stamp. `test_with_prefix` verifies the hidden filename sequence `.stamp`, `.test-stamp`, and `.extra-prefix-test-stamp`.

## Dependencies
The test imports `BuildStamp` from the crate root and uses `TempDir`. It also imports `PathBuf`, `Config`, and `Flags`, although those imports are unused under the current test body.

## Integration Points
These tests validate assumptions used by build steps that create prefixed stamps for specific Cargo output products. They also protect the content-comparison contract relied on by rebuild decisions.

## Risks
The tests are narrow and do not cover `clear_if_dirty`, the stamp constructors for Cargo outputs, or smart stamp hashing. Direct mutation of the private `stamp` field is valid because the tests are in a child module, but it also means external API-only behavior is not the only thing being tested.

## Test and Build Signals
Expected signals are two specific panic messages and successful filesystem round-trips in a temporary directory. Failures indicate broken prefix validation, path renaming, exact byte comparison, or idempotent removal behavior.
