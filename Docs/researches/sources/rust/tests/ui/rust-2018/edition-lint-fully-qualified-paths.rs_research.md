# Research: sources/rust/tests/ui/rust-2018/edition-lint-fully-qualified-paths.rs
## Purpose
This listed file exercises Rust 2018 edition migration, keyword, path, extern crate, and lint behavior for `edition-lint-fully-qualified-paths`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `main`
- Attributes present: `#![deny(absolute_paths_not_starting_with_crate)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition: 2015`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `edition: 2015`, `run-rustfix`.
- Inline diagnostic expectation markers: 6.
- Crate/item attributes influencing the build: `#![deny(absolute_paths_not_starting_with_crate)]`.
- Source size: 28 line(s), 641 byte(s), from the listed file only.
