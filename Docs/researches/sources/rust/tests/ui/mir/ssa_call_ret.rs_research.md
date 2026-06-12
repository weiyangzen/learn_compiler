# Research: sources/rust/tests/ui/mir/ssa_call_ret.rs

## Purpose
This UI test exercises MIR construction, validation, optimization, or codegen behavior through `ssa_call_ret`. The leading in-file note says: Regression test for issue #117331, where variable 'a' was misidentified as. It is primarily compile-pass coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function f`, `function g`.
- Attributes visible in the source include `#![feature(custom_mir, core_intrinsics)]`, `#[custom_mir(dialect = "runtime", phase = "optimized")]`, `#[inline(never)]`.
- Imported APIs/crates include `core::intrinsics::mir::*`.
- Notable language/library signals include where clauses.
- Size signal: 31 total line(s), 28 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include for loops, explicit returns.
- No conventional `main` entry point is present; the file is intended as a library-style, auxiliary, parser, or missing-entry diagnostic case.
- The absence of inline error markers means the important flow signal is successful compilation, running, or stable MIR/debug output generation.

## Dependencies
- Imports/crates referenced in source: `core::intrinsics::mir::*`.
- Edition/test mode directives: `edition:2021`.
- Compiler option dependencies: `compile-flags: --crate-type=lib`.
- Feature gates/unstable attributes: `#![feature(custom_mir, core_intrinsics)]`.

## Integration Points
The test integrates with MIR build/typeck/validation and, for codegen-oriented cases, the backend path exercised by UI tests. Its observable contract is the UI harness comparison against pass/build output expectations, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Because this is a pass/build-style regression, the main risk is an internal compiler error, changed MIR/codegen behavior, or an accidentally introduced diagnostic.
- Custom compiler flags make the test sensitive to phase ordering and option-specific behavior.
- Edition-specific parsing or capture semantics are part of the contract.
- Unstable features or unsafe constructs are present, so validation may depend on nightly-only language behavior.

## Test/Build Signals
- Harness directives present: `edition:2021`; `compile-flags: --crate-type=lib`; `build-pass`; `needs-unwind`.
- No inline diagnostic annotations were found, so success is inferred from compile/run/build directives or default pass expectations.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
