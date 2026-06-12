# Research: sources/rust/tests/ui/mir/validate/critical-edge.rs

## Purpose
This UI test exercises MIR construction, validation, optimization, or codegen behavior, MIR validator invariants through `critical-edge`. The leading in-file note says: Optimized MIR shouldn't have critical call edges. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function f`.
- Attributes visible in the source include `#![feature(custom_mir, core_intrinsics)]`, `#[custom_mir(dialect = "runtime", phase = "optimized")]`, `#[inline(always)]`.
- Imported APIs/crates include `core::intrinsics::mir::*`.
- Size signal: 34 total line(s), 30 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include match expressions.
- No conventional `main` entry point is present; the file is intended as a library-style, auxiliary, parser, or missing-entry diagnostic case.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Imports/crates referenced in source: `core::intrinsics::mir::*`.
- Edition/test mode directives: `edition: 2021`.
- Compiler option dependencies: `compile-flags: --crate-type=lib`.
- Feature gates/unstable attributes: `#![feature(custom_mir, core_intrinsics)]`.

## Integration Points
The test integrates with MIR build/typeck/validation and, for codegen-oriented cases, the backend path exercised by UI tests. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Custom compiler flags make the test sensitive to phase ordering and option-specific behavior.
- Edition-specific parsing or capture semantics are part of the contract.
- Unstable features or unsafe constructs are present, so validation may depend on nightly-only language behavior.

## Test/Build Signals
- Harness directives present: `build-fail`; `edition: 2021`; `compile-flags: --crate-type=lib`; `failure-status: 101`; `dont-check-compiler-stderr`.
- Expected diagnostic annotations found: 2 distinct annotation(s). Representative annotations: `ERROR broken MIR in Item`; `ERROR encountered critical edge in 'Call' terminator`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
