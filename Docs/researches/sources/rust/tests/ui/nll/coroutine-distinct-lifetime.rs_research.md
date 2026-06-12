# Research: sources/rust/tests/ui/nll/coroutine-distinct-lifetime.rs

## Purpose
This UI test exercises non-lexical lifetime borrow checking through `coroutine-distinct-lifetime`. The leading in-file note says: Test for issue #47189. Here, both 's' and 't' are live for the. It is primarily compile-pass coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function foo`, `function main`.
- Attributes visible in the source include `#![feature(coroutines)]`, `#[coroutine]`.
- Size signal: 27 total line(s), 21 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include for loops, move closures, closures.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- The absence of inline error markers means the important flow signal is successful compilation, running, or stable MIR/debug output generation.

## Dependencies
- Feature gates/unstable attributes: `#![feature(coroutines)]`.

## Integration Points
The test integrates with NLL region inference, closure region requirements, and borrow check reporting. Its observable contract is the UI harness comparison against pass/build output expectations, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Because this is a pass/build-style regression, the main risk is an internal compiler error, changed MIR/codegen behavior, or an accidentally introduced diagnostic.
- Unstable features or unsafe constructs are present, so validation may depend on nightly-only language behavior.

## Test/Build Signals
- Harness directives present: `check-pass`.
- No inline diagnostic annotations were found, so success is inferred from compile/run/build directives or default pass expectations.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
