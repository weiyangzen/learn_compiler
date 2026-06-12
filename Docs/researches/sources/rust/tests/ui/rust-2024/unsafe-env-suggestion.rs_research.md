# Research: sources/rust/tests/ui/rust-2024/unsafe-env-suggestion.rs
## Purpose
This listed file exercises Rust 2024 edition migration, keyword, prelude, unsafe, and lexical behavior for `unsafe-env-suggestion`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `main`
- Attributes present: `#![deny(deprecated_safe_2024)]`, `#[deny(unused_unsafe)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `std::env`.
- Notable library paths referenced: `std::env`.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2015`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `edition:2015`, `run-rustfix`.
- Inline diagnostic expectation markers: 4.
- Crate/item attributes influencing the build: `#![deny(deprecated_safe_2024)]`, `#[deny(unused_unsafe)]`.
- Source size: 21 line(s), 470 byte(s), from the listed file only.
