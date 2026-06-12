# Research: sources/rust/tests/ui/rust-2024/unsafe-extern-blocks/extern-items-unsafe.rs
## Purpose
This listed file exercises Rust 2024 unsafe extern block and extern item diagnostics for `extern-items-unsafe`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `test2`
- fn `test3`
- fn `main`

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
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `revisions: edition2021 edition2024`, `[edition2021] edition:2021`, `[edition2024] edition:2024`.
- Inline diagnostic expectation markers: 2.
- Source size: 22 line(s), 377 byte(s), from the listed file only.
