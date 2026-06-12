# Research: sources/rust/src/tools/clippy/tests/ui/unnecessary_box_returns.rs

## Purpose
Clippy UI regression fixture for `unnecessary_box_returns`, focused on unfixable or intentionally non-rustfixable cases. The file is 77 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unnecessary_box_returns`.
- Crate attributes/directives include: `warn(clippy::unnecessary_box_returns)`, `@no-rustfix`.
- Functions: `baz`, `bxed_usize`, `_bxed_foo`, `bxed_foo`, `bxed_str`, `boxed_usize`, `default`, `string`, `into_huge`, `main`.
- Types and traits: `Foo`, `Huge`, `HasHuge`, `Bar`.
- Modules/macros: none declared in this file.
- Method-call surface under test includes: `to_string`, `into_boxed_str`.
- Macro-call surface includes: `world`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `baz`, `bxed_usize`, `_bxed_foo`, `bxed_foo`, `bxed_str`, and 4 more isolate individual cases.

## Dependencies
The fixture uses only prelude/core language constructs unless individual examples introduce fully qualified paths inline.

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Compiletest header directives alter harness behavior for this fixture, such as aux builds, rustfix, revisions, or edition selection.

## Risks
- Rustfix output is intentionally disabled; accidental suggestion-applicability changes may not be caught by `.fixed` output.

## Test/build signals
- Compiletest directives: `@no-rustfix`.
- Expected diagnostics are encoded with 4 `//~` annotations.
- The file opts out of rustfix reference generation.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
