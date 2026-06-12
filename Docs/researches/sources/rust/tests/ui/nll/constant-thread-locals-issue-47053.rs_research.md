# Research: sources/rust/tests/ui/nll/constant-thread-locals-issue-47053.rs

## Purpose
This UI test exercises non-lexical lifetime borrow checking through `constant-thread-locals-issue-47053`. The leading in-file note says: Regression test for issue #47053. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function main`, `static FOO`, `static item`.
- Attributes visible in the source include `#![feature(thread_local)]`, `#[thread_local]`.
- Size signal: 11 total line(s), 7 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include for loops.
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
- No explicit harness directives were found; default UI compile behavior applies.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR cannot assign to immutable static item 'FOO' [E0594]`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
