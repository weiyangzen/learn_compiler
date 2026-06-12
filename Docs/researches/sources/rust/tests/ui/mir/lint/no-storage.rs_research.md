# Research: sources/rust/tests/ui/mir/lint/no-storage.rs

## Purpose
This UI test exercises MIR construction, validation, optimization, or codegen behavior, MIR lint and storage-marker validation through `no-storage`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function f`.
- Attributes visible in the source include `#![feature(custom_mir, core_intrinsics)]`, `#[custom_mir(dialect = "built")]`.
- Imported APIs/crates include `core`, `core::intrinsics::mir::*`.
- Size signal: 31 total line(s), 29 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include match expressions.
- No conventional `main` entry point is present; the file is intended as a library-style, auxiliary, parser, or missing-entry diagnostic case.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Imports/crates referenced in source: `core`; `core::intrinsics::mir::*`.
- Compiler option dependencies: `compile-flags: -Zlint-mir --crate-type=lib -Ztreat-err-as-bug`.
- Feature gates/unstable attributes: `#![feature(custom_mir, core_intrinsics)]`.

## Integration Points
The test integrates with MIR build/typeck/validation and, for codegen-oriented cases, the backend path exercised by UI tests. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Custom compiler flags make the test sensitive to phase ordering and option-specific behavior.
- Unstable features or unsafe constructs are present, so validation may depend on nightly-only language behavior.

## Test/Build Signals
- Harness directives present: `compile-flags: -Zlint-mir --crate-type=lib -Ztreat-err-as-bug`; `failure-status: 101`; `dont-check-compiler-stderr`; `regex-error-pattern: use of local .*, which has no storage here`.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR broken MIR`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
