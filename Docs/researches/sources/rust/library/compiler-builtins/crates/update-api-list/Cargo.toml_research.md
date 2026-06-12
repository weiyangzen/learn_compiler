# Research: sources/rust/library/compiler-builtins/crates/update-api-list/Cargo.toml

## Purpose

This manifest defines a private helper crate for checking generated API lists and marker-delimited sorted blocks.

## Important APIs/Data Structures

Dependencies are workspace `api-list-common`, `getopts`, `glob`, `pretty_assertions`, and `regex`, though the listed source in this subset uses only a small part of them.

## Control Flow

Cargo builds the helper library and its tests. The test target scans tracked files and validates marker-delimited lists against `etc/function-list.txt`.

## Dependencies

The crate depends on workspace layout because `src/lib.rs` derives the compiler-builtins workspace root from `CARGO_MANIFEST_DIR`.

## Integration Points

It integrates with tidy-style checks for benchmark/API list blocks and the generated function-list artifacts.

## Risks

Dependency or workspace layout drift can break root detection or tests that expect files to be under the compiler-builtins workspace.

## Test/Build Signals

Build signal is `cargo test -p update-api-list`, especially `tests/all.rs::tidy_lists`.
