# Research: sources/rust/src/tools/clippy/tests/ui/unnecessary_clippy_cfg.rs

## Purpose
Clippy UI regression fixture for `duplicated_attributes` with supporting coverage for `unnecessary_clippy_cfg`, `non_minimal_cfg`, focused on unfixable or intentionally non-rustfixable cases. The file is 25 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `duplicated_attributes`, `unnecessary_clippy_cfg`, `non_minimal_cfg`.
- Crate attributes/directives include: `allow(clippy::duplicated_attributes)`, `warn(clippy::unnecessary_clippy_cfg)`, `cfg_attr(clippy, deny(clippy::non_minimal_cfg))`, `cfg_attr(clippy, deny(dead_code, clippy::non_minimal_cfg))`, `@no-rustfix`.
- Functions: `main`.
- Types and traits: `Bar`.
- Modules/macros: none declared in this file.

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
- Expected diagnostics are encoded with 8 `//~` annotations.
- The file opts out of rustfix reference generation.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
