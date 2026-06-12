# Research: sources/rust/tests/ui/mut/mutable-enum-indirect.rs

## Purpose
This UI test exercises mutable binding/reference diagnostics through `mutable-enum-indirect`. The leading in-file note says: Tests that an '&' pointer to something inherently mutable is itself. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function bar`, `function main`, `struct NoSync`, `enum Foo`, `impl !Sync for NoSync`.
- Attributes visible in the source include `#![feature(negative_impls)]`.
- Imported APIs/crates include `std::marker::Sync`.
- Size signal: 20 total line(s), 13 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include for loops.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Imports/crates referenced in source: `std::marker::Sync`.
- Feature gates/unstable attributes: `#![feature(negative_impls)]`.

## Integration Points
The test integrates with pattern binding mutability, borrow checking, and lint/diagnostic suggestions. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Unstable features or unsafe constructs are present, so validation may depend on nightly-only language behavior.

## Test/Build Signals
- No explicit harness directives were found; default UI compile behavior applies.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR 'NoSync' cannot be shared between threads safely [E0277]`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
