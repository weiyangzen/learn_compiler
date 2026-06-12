# Research: sources/rust/tests/ui/rust-2024/raw-gen-lt.rs
## Purpose
This listed file exercises Rust 2024 edition migration, keyword, prelude, unsafe, and lexical behavior for `raw-gen-lt`. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- fn `foo`
- fn `main`
- Attributes present: `#![deny(keyword_idents_2024)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition: 2021`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.

## Test/Build Signals
- Compiletest directives observed: `edition: 2021`, `check-pass`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![deny(keyword_idents_2024)]`.
- Source size: 8 line(s), 99 byte(s), from the listed file only.
