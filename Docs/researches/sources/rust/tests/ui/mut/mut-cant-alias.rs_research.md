# Research: sources/rust/tests/ui/mut/mut-cant-alias.rs

## Purpose
This UI test exercises mutable binding/reference diagnostics through `mut-cant-alias`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function main`, `function use_mut`, `function use_ref`, `trait Fake`, `impl Fake for T`.
- Imported APIs/crates include `std::cell::RefCell`.
- Size signal: 15 total line(s), 10 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include for loops.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Imports/crates referenced in source: `std::cell::RefCell`.

## Integration Points
The test integrates with pattern binding mutability, borrow checking, and lint/diagnostic suggestions. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.

## Test/Build Signals
- No explicit harness directives were found; default UI compile behavior applies.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR cannot borrow`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
