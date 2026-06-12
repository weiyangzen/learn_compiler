# Research: sources/rust/tests/ui/rust-2024/unsafe-env.rs
## Purpose
This listed file exercises Rust 2024 edition migration, keyword, prelude, unsafe, and lexical behavior for `unsafe-env`. Source comments summarize the scenario as: [e2024]~^ ERROR call to unsafe function `std::env::set_var` is unsafe. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `unsafe_fn`
- fn `safe_fn`
- fn `main`
- Attributes present: `#[deny(unsafe_op_in_unsafe_fn)]`, `#[deny(unused_unsafe)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `std::env`.
- Notable library paths referenced: `std::env`.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `[e2021] edition: 2021`, `[e2024] edition: 2024`.
- Revision-specific annotations mean the test is run in multiple compiletest configurations with different expected diagnostics.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `revisions: e2021 e2024`, `[e2021] edition: 2021`, `[e2024] edition: 2024`.
- Inline diagnostic expectation markers: 3.
- Crate/item attributes influencing the build: `#[deny(unsafe_op_in_unsafe_fn)]`, `#[deny(unused_unsafe)]`.
- Source size: 39 line(s), 974 byte(s), from the listed file only.
