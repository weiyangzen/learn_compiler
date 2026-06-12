# Research: sources/rust/tests/ui/rust-2024/prelude-migration/future-poll-already-future.rs
## Purpose
This listed file exercises Rust 2024 prelude migration compatibility diagnostics for `future-poll-already-future`. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- fn `main`
- fn `context`
- Attributes present: `#![deny(rust_2024_prelude_collisions)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Async syntax or future construction is present, so edition parsing and lowered async forms participate in the test.

## Dependencies
- Imports: `std::future::Future`.
- Notable library paths referenced: `std::future`.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `[e2021] edition: 2021`, `[e2024] edition: 2024`.
- Revision-specific annotations mean the test is run in multiple compiletest configurations with different expected diagnostics.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.

## Test/Build Signals
- Compiletest directives observed: `revisions: e2021 e2024`, `[e2021] edition: 2021`, `[e2024] edition: 2024`, `check-pass`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![deny(rust_2024_prelude_collisions)]`.
- Source size: 16 line(s), 287 byte(s), from the listed file only.
