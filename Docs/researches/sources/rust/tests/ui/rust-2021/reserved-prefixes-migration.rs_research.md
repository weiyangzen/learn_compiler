# Research: sources/rust/tests/ui/rust-2021/reserved-prefixes-migration.rs
## Purpose
This listed file exercises Rust 2021 edition migration, prelude collision, keyword, panic, and reserved-prefix behavior for `reserved-prefixes-migration`. In compiletest terms, it is expected to type-check/compile without diagnostics; it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- macro `m2`
- macro `m3`
- fn `main`
- macro `quote`
- Attributes present: `#![warn(rust_2021_prefixes_incompatible_syntax)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Macro expansion is part of the control path; name resolution or diagnostics may occur after expansion rather than directly at the written call site.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2018`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `check-pass`, `run-rustfix`, `edition:2018`.
- Inline diagnostic expectation markers: 10.
- Crate/item attributes influencing the build: `#![warn(rust_2021_prefixes_incompatible_syntax)]`.
- Source size: 38 line(s), 1000 byte(s), from the listed file only.
