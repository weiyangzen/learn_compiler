# Research: sources/rust/tests/ui/rust-2024/unsafe-extern-blocks/unsafe-extern-suggestion.rs
## Purpose
This listed file exercises Rust 2024 unsafe extern block and extern item diagnostics for `unsafe-extern-suggestion`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `main`
- Attributes present: `#![deny(missing_unsafe_on_extern)]`, `#![allow(unused)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Extern declarations or FFI attributes are parsed/type-checked as part of the compile-time path.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2015`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `edition:2015`, `run-rustfix`.
- Inline diagnostic expectation markers: 2.
- Crate/item attributes influencing the build: `#![deny(missing_unsafe_on_extern)]`, `#![allow(unused)]`.
- Source size: 19 line(s), 403 byte(s), from the listed file only.
