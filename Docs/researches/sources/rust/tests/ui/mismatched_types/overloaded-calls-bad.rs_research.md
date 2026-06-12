# Research: sources/rust/tests/ui/mismatched_types/overloaded-calls-bad.rs

## Purpose
This UI test exercises type mismatch diagnostics and suggestions through `overloaded-calls-bad`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function call_mut`, `function call_once`, `function main`, `struct S`, `struct F`, `type alias Output`, `impl FnMut<(isize,)> for S`, `impl FnOnce<(isize,)> for S`, `impl FnOnce<(i32,)> for F`.
- Attributes visible in the source include `#![feature(fn_traits, unboxed_closures)]`.
- Imported APIs/crates include `std::ops::FnMut`.
- Size signal: 43 total line(s), 33 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include match expressions, for loops.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Imports/crates referenced in source: `std::ops::FnMut`.
- Feature gates/unstable attributes: `#![feature(fn_traits, unboxed_closures)]`.

## Integration Points
The test integrates with type checker expectation handling and diagnostic suggestion machinery. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Unstable features or unsafe constructs are present, so validation may depend on nightly-only language behavior.

## Test/Build Signals
- No explicit harness directives were found; default UI compile behavior applies.
- Expected diagnostic annotations found: 3 distinct annotation(s). Representative annotations: `ERROR mismatched types`; `ERROR function takes 1 argument but 0 arguments were supplied`; `ERROR function takes 1 argument but 2 arguments were supplied`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
