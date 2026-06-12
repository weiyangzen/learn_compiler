# Research: sources/rust/src/tools/clippy/tests/ui/unnecessary_semicolon.rs

## Purpose
Clippy UI regression fixture for `unnecessary_semicolon` with supporting coverage for `single_match`, focused on edition-sensitive behavior. The file is 74 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unnecessary_semicolon`, `single_match`.
- Crate attributes/directives include: `warn(clippy::unnecessary_semicolon)`, `feature(postfix_match)`, `allow(clippy::single_match)`, `@revisions: edition2021 edition2024`, `@[edition2021] edition:2021`, `@[edition2024] edition:2024`.
- Functions: `no_lint`, `main`, `borrow_issue`, `no_borrow_issue`, `issue14100`, `issue15426`.
- Types and traits: none declared in this file.
- Modules/macros: none declared in this file.
- Method-call surface under test includes: `borrow`.
- Macro-call surface includes: `dbg`, `println`, `vec`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `no_lint`, `borrow_issue`, `no_borrow_issue`, `issue14100`, `issue15426` isolate individual cases.

## Dependencies
The fixture uses only prelude/core language constructs unless individual examples introduce fully qualified paths inline.

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Compiletest header directives alter harness behavior for this fixture, such as aux builds, rustfix, revisions, or edition selection.

## Risks
- Edition revisions can diverge in expected diagnostics and suggestions.

## Test/build signals
- Compiletest directives: `@revisions: edition2021 edition2024`; `@[edition2021] edition:2021`; `@[edition2024] edition:2024`.
- Expected diagnostics are encoded with 4 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
