# Research: sources/rust/tests/ui/rust-2024/unsafe-attributes/unsafe-attribute-marked.rs
## Purpose
This listed file exercises Rust 2024 unsafe attribute migration and diagnostics for `unsafe-attribute-marked`. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- fn `main`
- Attributes present: `#[unsafe(no_mangle)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Extern declarations or FFI attributes are parsed/type-checked as part of the compile-time path.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `revisions: edition2021 edition2024`, `[edition2021] edition:2021`, `[edition2024] edition:2024`.
- Revision-specific annotations mean the test is run in multiple compiletest configurations with different expected diagnostics.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.

## Test/Build Signals
- Compiletest directives observed: `revisions: edition2021 edition2024`, `[edition2021] edition:2021`, `[edition2024] edition:2024`, `check-pass`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#[unsafe(no_mangle)]`.
- Source size: 10 line(s), 174 byte(s), from the listed file only.
