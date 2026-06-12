# Research: sources/rust/tests/ui/mir/lint/call-overlap.rs

## Purpose
This UI test exercises MIR construction, validation, optimization, or codegen behavior, MIR lint and storage-marker validation through `call-overlap`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function main`, `function f`.
- Attributes visible in the source include `#![feature(custom_mir, core_intrinsics)]`, `#[custom_mir(dialect = "runtime", phase = "optimized")]`.
- Imported APIs/crates include `core`, `core::intrinsics::mir::*`.
- Size signal: 25 total line(s), 21 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control flow is minimal; the test relies mainly on item declarations, type relationships, or single-expression bodies.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Imports/crates referenced in source: `core`; `core::intrinsics::mir::*`.
- Compiler option dependencies: `compile-flags: -Zlint-mir -Ztreat-err-as-bug`.
- Feature gates/unstable attributes: `#![feature(custom_mir, core_intrinsics)]`.

## Integration Points
The test integrates with MIR build/typeck/validation and, for codegen-oriented cases, the backend path exercised by UI tests. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Custom compiler flags make the test sensitive to phase ordering and option-specific behavior.
- Unstable features or unsafe constructs are present, so validation may depend on nightly-only language behavior.

## Test/Build Signals
- Harness directives present: `compile-flags: -Zlint-mir -Ztreat-err-as-bug`; `build-fail`; `failure-status: 101`; `dont-check-compiler-stderr`.
- Expected diagnostic annotations found: 2 distinct annotation(s). Representative annotations: `ERROR broken MIR`; `ERROR encountered overlapping memory in 'Move' arguments to 'Call'`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
