# Research: sources/rust/tests/ui/entry-point/auxiliary/main_functions.rs

## Purpose
This UI test validates Rust entry point discovery, imported `main` handling, allowed signatures, and diagnostics for invalid main functions. The file-specific focus is `main_functions.rs` (main functions).

## Important APIs/Data Structures
- Functions/methods: `boilerplate`, `local_codegen`.
- Attributes/directives in code: `inline`.

## Control Flow
- The flow is organized through helper functions such as `boilerplate`, `local_codegen`, with compiletest invoking the crate as directed by the header annotations.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates resolver entry-point discovery, item import visibility, main signature validation, crate type handling, and codegen/run-pass checks.
- Auxiliary-crate usage means metadata export/import must remain consistent across compiletest stages.

## Risks
- entry-point detection can be affected by resolver imports, crate type, and signature validation order.

## Test/Build Signals
- A successful compile, expected compile failure, or lint emission is determined by the source directives and inline annotations.
- The source has 4 line(s), so review should focus on the local regression rather than broad project behavior.
