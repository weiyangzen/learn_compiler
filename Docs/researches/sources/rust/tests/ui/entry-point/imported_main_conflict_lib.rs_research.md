# Research: sources/rust/tests/ui/entry-point/imported_main_conflict_lib.rs

## Purpose
This UI test validates Rust entry point discovery, imported `main` handling, allowed signatures, and diagnostics for invalid main functions. The file-specific focus is `imported_main_conflict_lib.rs` (imported main conflict lib).

## Important APIs/Data Structures
- Attributes/directives in code: `#![crate_type]`.

## Control Flow
- The test is primarily item-level: parser, name resolution, type checking, linting, or metadata generation is the observable flow.

## Dependencies
- imports `m1::*`, `m2::*`.

## Integration Points
- Integrates resolver entry-point discovery, item import visibility, main signature validation, crate type handling, and codegen/run-pass checks.

## Risks
- entry-point detection can be affected by resolver imports, crate type, and signature validation order.

## Test/Build Signals
- Compiletest directives visible in the source: `check-pass`.
- A successful compile, expected compile failure, or lint emission is determined by the source directives and inline annotations.
- The source has 10 line(s), so review should focus on the local regression rather than broad project behavior.
