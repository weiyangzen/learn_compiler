# Research: sources/rust/tests/ui/nll/borrowck-thread-local-static-mut-borrow-outlives-fn.rs

## Purpose
This UI test exercises non-lexical lifetime borrow checking through `borrowck-thread-local-static-mut-borrow-outlives-fn`. The leading in-file note says: FIXME(#54366) - We probably shouldn't allow #[thread_local] static mut to get a 'static lifetime.. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function new`, `function main`, `struct S1`, `static to`, `static lifetime`, `static X1`, `static u64`, `impl S1`.
- Attributes visible in the source include `#[thread_local]`, `#![feature(thread_local)]`.
- Size signal: 25 total line(s), 19 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include unsafe blocks or items.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Feature gates/unstable attributes: `#![feature(thread_local)]`.

## Integration Points
The test integrates with NLL region inference, closure region requirements, and borrow check reporting. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Unstable features or unsafe constructs are present, so validation may depend on nightly-only language behavior.

## Test/Build Signals
- Harness directives present: `run-pass`.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `WARN mutable reference to mutable static [static_mut_refs]`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
