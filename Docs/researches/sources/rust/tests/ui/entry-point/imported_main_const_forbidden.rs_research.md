# Research: sources/rust/tests/ui/entry-point/imported_main_const_forbidden.rs

## Purpose
This UI test validates Rust entry point discovery, imported `main` handling, allowed signatures, and diagnostics for invalid main functions. The file-specific focus is `imported_main_const_forbidden.rs` (imported main const forbidden). It carries expected diagnostics such as `ERROR `main` function not found in crate`.

## Important APIs/Data Structures
- Constants/statics: `const BAR`.
- Expected diagnostics: `ERROR `main` function not found in crate`.

## Control Flow
- The test is primarily item-level: parser, name resolution, type checking, linting, or metadata generation is the observable flow.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- imports `foo::BAR as main`.

## Integration Points
- Integrates resolver entry-point discovery, item import visibility, main signature validation, crate type handling, and codegen/run-pass checks.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- entry-point detection can be affected by resolver imports, crate type, and signature validation order.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 5 line(s), so review should focus on the local regression rather than broad project behavior.
