# Research: sources/rust/src/tools/clippy/tests/ui/unnecessary_cast_unfixable.rs

## Purpose
Clippy UI regression fixture for `unnecessary_cast`, focused on unfixable or intentionally non-rustfixable cases, machine-applicable rustfix suggestions. The file is 26 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unnecessary_cast`.
- Crate attributes/directives include: `warn(clippy::unnecessary_cast)`, `@no-rustfix`.
- Functions: `main`, `query`.
- Types and traits: `Vtbl`, `TearOff`.
- Modules/macros: `issue11113`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `query` isolate individual cases; modules `issue11113` group issue regressions or special environments.

## Dependencies
The fixture uses only prelude/core language constructs unless individual examples introduce fully qualified paths inline.

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Compiletest header directives alter harness behavior for this fixture, such as aux builds, rustfix, revisions, or edition selection.

## Risks
- Rustfix output is intentionally disabled; accidental suggestion-applicability changes may not be caught by `.fixed` output.
- Unsafe-code examples must preserve safety-comment/doc placement and should not be simplified away.

## Test/build signals
- Compiletest directives: `@no-rustfix`.
- Expected diagnostics are encoded with 2 `//~` annotations.
- The file opts out of rustfix reference generation.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
