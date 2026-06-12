# Research: sources/rust/tests/ui/entry-point/imported_main_from_extern_crate_wrong_type.rs

## Purpose
This UI test validates Rust entry point discovery, imported `main` handling, allowed signatures, and diagnostics for invalid main functions. The file-specific focus is `imported_main_from_extern_crate_wrong_type.rs` (imported main from extern crate wrong type). It carries expected diagnostics such as `ERROR `main` function has wrong type`.

## Important APIs/Data Structures
- Expected diagnostics: `ERROR `main` function has wrong type`.

## Control Flow
- The test is primarily item-level: parser, name resolution, type checking, linting, or metadata generation is the observable flow.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- declares extern crates `bad_main_functions`.
- compiletest auxiliary directives: `aux-build:bad_main_functions.rs`.

## Integration Points
- Integrates resolver entry-point discovery, item import visibility, main signature validation, crate type handling, and codegen/run-pass checks.
- Auxiliary-crate usage means metadata export/import must remain consistent across compiletest stages.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- entry-point detection can be affected by resolver imports, crate type, and signature validation order.

## Test/Build Signals
- Compiletest directives visible in the source: `aux-build:bad_main_functions.rs`.
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 6 line(s), so review should focus on the local regression rather than broad project behavior.
