# Research: sources/rust/src/tools/compiletest/src/directives/auxiliary/tests.rs

## Purpose

This file unit-tests parsing logic in `directives/auxiliary.rs`. It documents accepted `aux-crate` and `proc-macro` directive value forms, including optional extern modifiers.

## Important APIs and Data Structures

- Tests construct expected `AuxCrate` and `ProcMacro` values directly.
- `parse_aux_crate()` is checked for `name=path` and `modifier:name=path`.
- `parse_proc_macro()` is checked for `path` and `modifier:path`.

## Control Flow

Each test calls the private parser through `use super::*`, compares the result with an expected struct, or marks an invalid parse with `#[should_panic]`.

## Dependencies

The file depends only on the parent module's private parser functions and data types, plus Rust's built-in test harness.

## Integration Points

These tests protect the values later used by `parse_and_update_aux()`, `TestProps::aux`, runtest auxiliary compilation, and up-to-date input discovery.

## Risks

Coverage is intentionally narrow: it does not test whitespace, empty fields, repeated directives, or `AuxProps::all_aux_path_strings()`. The invalid case only covers a missing `name=`.

## Test and Build Signals

Passing `cargo test` or bootstrap compiletest unit tests confirms the parser accepts current directive examples and preserves panic text for the invalid `aux-crate` case.
