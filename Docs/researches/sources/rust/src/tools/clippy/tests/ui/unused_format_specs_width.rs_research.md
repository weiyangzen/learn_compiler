# Research: sources/rust/src/tools/clippy/tests/ui/unused_format_specs_width.rs

## Purpose
Clippy UI regression fixture for `unused_format_specs` with supporting coverage for `zero_ptr`, `manual_dangling_ptr`, focused on unfixable or intentionally non-rustfixable cases. The file is 41 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unused_format_specs`, `zero_ptr`, `manual_dangling_ptr`.
- Crate attributes/directives include: `warn(clippy::unused_format_specs)`, `allow(clippy::zero_ptr, clippy::manual_dangling_ptr)`, `@no-rustfix`.
- Functions: `main`.
- Types and traits: none declared in this file.
- Modules/macros: none declared in this file.
- Macro-call surface includes: `println`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples.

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
- Expected diagnostics are encoded with 18 `//~` annotations.
- The file opts out of rustfix reference generation.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
