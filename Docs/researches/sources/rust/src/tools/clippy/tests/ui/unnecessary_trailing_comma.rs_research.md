# Research: sources/rust/src/tools/clippy/tests/ui/unnecessary_trailing_comma.rs

## Purpose
Clippy UI regression fixture for `unnecessary_trailing_comma`, focused on machine-applicable rustfix suggestions. The file is 86 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unnecessary_trailing_comma`.
- Crate attributes/directives include: `warn(clippy::unnecessary_trailing_comma)`, `run-rustfix`.
- Functions: `main`, `simple`, `from_macro`.
- Types and traits: none declared in this file.
- Modules/macros: `from_macro`.
- Macro-call surface includes: `println`, `concat`, `print`, `macro_rules`, `from_macro`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `simple`, `from_macro` isolate individual cases; macros `from_macro` exercise expansion/span handling.

## Dependencies
The fixture uses only prelude/core language constructs unless individual examples introduce fully qualified paths inline.

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Compiletest header directives alter harness behavior for this fixture, such as aux builds, rustfix, revisions, or edition selection.
- Macro expansion and span provenance are explicit integration points for diagnostic placement.

## Risks
- Suggestion spans must remain machine-applicable because the test is expected to pass rustfix.

## Test/build signals
- Compiletest directives: `run-rustfix`.
- Expected diagnostics are encoded with 19 `//~` annotations.
- The file is a rustfix test and should produce a matching `.fixed` reference.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
