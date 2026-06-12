# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/tests/slow-tests/testdir.rs

## Purpose
This file provides temporary directories for slow integration tests, including optional symlinked roots for path-canonicalization scenarios.

## Important APIs and Data Structures
`TestDir` stores a UTF-8 path and a `keep` flag. Public constructors are `new`, `new_symlink`, `keep`, and `path`. Platform-specific `remove_dir_all` handles cleanup.

## Control Flow
`new_dir` creates a unique directory under the OS temp directory using process id and an atomic counter. On supported platforms, `new_symlink` creates a symlink path pointing to the real directory and returns that as the test path. `Drop` removes the target first if the path is a symlink, then removes the visible path unless `keep` was requested.

## Dependencies
It uses `std::fs`, atomics, platform symlink APIs, `paths::{Utf8Path, Utf8PathBuf}`, and platform cfgs for cleanup differences.

## Integration Points
`support::Project` uses `TestDir` for fixture materialization and user config directories. `main.rs` uses `new_symlink` for root symlink out-dir coverage.

## Risks
Symlink creation can require privileges on Windows, so callers gate those tests. Cleanup panics on failure. macOS canonicalizes temp dirs to avoid cargo package-id and LSP URI mismatches from symlinked temp roots.

## Test/Build Signals
Build validates platform cfg branches. Runtime signal comes from slow tests creating, using, and dropping temp dirs without leaking or path mismatches.
