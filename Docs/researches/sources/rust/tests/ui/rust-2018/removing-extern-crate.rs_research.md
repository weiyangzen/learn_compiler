# Research: sources/rust/tests/ui/rust-2018/removing-extern-crate.rs
## Purpose
This listed file exercises Rust 2018 edition migration, keyword, path, extern crate, and lint behavior for `removing-extern-crate`. In compiletest terms, it is expected to type-check/compile without diagnostics; it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `main`
- Attributes present: `#![warn(rust_2018_idioms)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Extern crates: `dummy_crate as foo`, `core`.

## Integration Points
- Compiletest integration directives connect this file to auxiliary crates or special build modes: `aux-build:dummy-crate.rs`.
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2018`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `edition:2018`, `aux-build:dummy-crate.rs`, `run-rustfix`, `check-pass`.
- Inline diagnostic expectation markers: 4.
- Crate/item attributes influencing the build: `#![warn(rust_2018_idioms)]`.
- Source size: 16 line(s), 377 byte(s), from the listed file only.
