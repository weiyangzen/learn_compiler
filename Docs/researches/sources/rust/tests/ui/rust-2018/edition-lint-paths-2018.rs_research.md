# Research: sources/rust/tests/ui/rust-2018/edition-lint-paths-2018.rs
## Purpose
This listed file exercises Rust 2018 edition migration, keyword, path, extern crate, and lint behavior for `edition-lint-paths-2018`. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- fn `main`
- Attributes present: `#![deny(absolute_paths_not_starting_with_crate)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Compiletest integration directives connect this file to auxiliary crates or special build modes: `compile-flags:--extern edition_lint_paths`, `aux-build:edition-lint-paths.rs`.
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2018`, `compile-flags:--extern edition_lint_paths`, `aux-build:edition-lint-paths.rs`.
- Compiler flags or environment directives are part of the contract: `compile-flags:--extern edition_lint_paths`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.

## Test/Build Signals
- Compiletest directives observed: `build-pass (FIXME(62277): could be check-pass?)`, `edition:2018`, `compile-flags:--extern edition_lint_paths`, `aux-build:edition-lint-paths.rs`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![deny(absolute_paths_not_starting_with_crate)]`.
- Source size: 10 line(s), 257 byte(s), from the listed file only.
