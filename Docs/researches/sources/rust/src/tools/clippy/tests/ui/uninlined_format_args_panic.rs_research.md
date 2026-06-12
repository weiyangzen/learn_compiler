# Research: sources/rust/src/tools/clippy/tests/ui/uninlined_format_args_panic.rs

## Purpose
Clippy UI regression fixture for `uninlined_format_args` with supporting coverage for `literal_string_with_formatting_args`, focused on edition-sensitive behavior. The file is 70 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `uninlined_format_args`, `literal_string_with_formatting_args`.
- Crate attributes/directives include: `warn(clippy::uninlined_format_args)`, `allow(clippy::literal_string_with_formatting_args)`, `@revisions: edition2018 edition2021 edition2024`, `@[edition2018] edition:2018`, `@[edition2021] edition:2021`, `@[edition2024] edition:2024`.
- Functions: `main`.
- Types and traits: none declared in this file.
- Modules/macros: none declared in this file.
- Macro-call surface includes: `println`, `panic`, `assert`, `debug_assert`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples.

## Dependencies
The fixture uses only prelude/core language constructs unless individual examples introduce fully qualified paths inline.

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Compiletest header directives alter harness behavior for this fixture, such as aux builds, rustfix, revisions, or edition selection.

## Risks
- Edition revisions can diverge in expected diagnostics and suggestions.

## Test/build signals
- Compiletest directives: `@revisions: edition2018 edition2021 edition2024`; `@[edition2018] edition:2018`; `@[edition2021] edition:2021`; `@[edition2024] edition:2024`.
- Expected diagnostics are encoded with 17 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
