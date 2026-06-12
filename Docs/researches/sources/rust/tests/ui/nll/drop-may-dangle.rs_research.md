# Research: sources/rust/tests/ui/nll/drop-may-dangle.rs

## Purpose
This UI test exercises non-lexical lifetime borrow checking through `drop-may-dangle`. The leading in-file note says: Basic test for liveness constraints: the region ('R1') that appears. It is primarily compile-pass coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function use_x`, `function main`, `function drop`, `struct WrapMayDangle`, `type alias of`, `impl Drop for WrapMayDangle<T>`.
- Attributes visible in the source include `#![allow(warnings)]`, `#![feature(dropck_eyepatch)]`, `#[may_dangle]`.
- Size signal: 35 total line(s), 27 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include conditional branches, for loops, unsafe blocks or items, explicit drops.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- The absence of inline error markers means the important flow signal is successful compilation, running, or stable MIR/debug output generation.

## Dependencies
- Feature gates/unstable attributes: `#![feature(dropck_eyepatch)]`.

## Integration Points
The test integrates with NLL region inference, closure region requirements, and borrow check reporting. Its observable contract is the UI harness comparison against pass/build output expectations, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Because this is a pass/build-style regression, the main risk is an internal compiler error, changed MIR/codegen behavior, or an accidentally introduced diagnostic.
- Unstable features or unsafe constructs are present, so validation may depend on nightly-only language behavior.

## Test/Build Signals
- Harness directives present: `check-pass`.
- No inline diagnostic annotations were found, so success is inferred from compile/run/build directives or default pass expectations.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
