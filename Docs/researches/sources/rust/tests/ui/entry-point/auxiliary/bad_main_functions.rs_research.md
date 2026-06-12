# Research: sources/rust/tests/ui/entry-point/auxiliary/bad_main_functions.rs

## Purpose
This UI test validates Rust entry point discovery, imported `main` handling, allowed signatures, and diagnostics for invalid main functions. The file-specific focus is `bad_main_functions.rs` (bad main functions). It carries expected diagnostics such as `ERROR: `main` function has wrong type [E0580]`.

## Important APIs/Data Structures
- Functions/methods: `boilerplate`.
- Expected diagnostics: `ERROR: `main` function has wrong type [E0580]`.

## Control Flow
- The flow is organized through helper functions such as `boilerplate`, with compiletest invoking the crate as directed by the header annotations.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates resolver entry-point discovery, item import visibility, main signature validation, crate type handling, and codegen/run-pass checks.
- Auxiliary-crate usage means metadata export/import must remain consistent across compiletest stages.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- entry-point detection can be affected by resolver imports, crate type, and signature validation order.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 2 line(s), so review should focus on the local regression rather than broad project behavior.
