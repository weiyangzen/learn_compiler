# Research: sources/rust/tests/ui/mir/validate/noncleanup-terminate.rs

## Purpose
This UI test exercises MIR construction, validation, optimization, or codegen behavior, MIR validator invariants through `noncleanup-terminate`. The leading in-file note says: Check that validation rejects terminate terminator in a non-cleanup block.. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function main`.
- Attributes visible in the source include `#![feature(custom_mir, core_intrinsics)]`, `#[custom_mir(dialect = "built")]`.
- Imported APIs/crates include `core`, `core::intrinsics::mir::*`.
- Size signal: 18 total line(s), 15 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control flow is minimal; the test relies mainly on item declarations, type relationships, or single-expression bodies.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Imports/crates referenced in source: `core`; `core::intrinsics::mir::*`.
- Feature gates/unstable attributes: `#![feature(custom_mir, core_intrinsics)]`.

## Integration Points
The test integrates with MIR build/typeck/validation and, for codegen-oriented cases, the backend path exercised by UI tests. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Unstable features or unsafe constructs are present, so validation may depend on nightly-only language behavior.

## Test/Build Signals
- Harness directives present: `failure-status: 101`; `dont-check-compiler-stderr`.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR terminate on non-cleanup block`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
