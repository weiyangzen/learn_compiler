# Research: sources/rust/src/tools/rust-analyzer/xtask/src/tidy.rs

## Purpose

Defines rust-analyzer tidy checks for documentation synchronization, source formatting hygiene, Cargo manifest rules, license allowlists, and test mark pairing.

## Important APIs and Data Structures

The entry point is `Tidy::run`. Important helpers are `check_lsp_extensions_docs`, `files_are_tidy`, `check_cargo_toml`, `check_licenses`, `check_test_attrs`, `check_trailing_ws`, `TidyDocs`, `TidyMarks`, `stable_hash`, and `find_marks`.

## Control Flow

`run` executes three broad checks. LSP extension docs compare a stable hash from `lsp/ext.rs` with a hash embedded in the book. File tidy walks crate files, dispatching Rust files to test/doc/mark/trailing-whitespace checks and TOML files to dependency-version rules. License checking compares `cargo metadata` output to a fixed allowlist.

## Dependencies

Depends on `xshell`, `itertools`, `HashSet`, project-root/list-file helpers, Cargo metadata output, and the layout of the rust-analyzer crates and docs directories.

## Integration Points

This file is integrated as an xtask check and also contains a `#[test]` that runs `Tidy`. It enforces local conventions that affect crate documentation, manifest style, and test instrumentation across rust-analyzer.

## Risks

Risks include panics instead of accumulated diagnostics, a manually maintained license allowlist, path-based exclusions that may become stale, and simple string parsing of `cargo metadata` license fields rather than structured JSON.

## Test and Build Signals

The primary signal is running the tidy xtask or its test. Failures give direct paths for missing module docs, trailing whitespace, unpaired marks, disallowed `#[should_panic]`, manifest dependency version issues, and license allowlist changes.
