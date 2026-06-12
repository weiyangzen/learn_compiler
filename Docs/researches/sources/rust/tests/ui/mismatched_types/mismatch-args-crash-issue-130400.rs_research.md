# Research: sources/rust/tests/ui/mismatched_types/mismatch-args-crash-issue-130400.rs

## Purpose
This UI test exercises type mismatch diagnostics and suggestions through `mismatch-args-crash-issue-130400`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function foo`, `function main`, `trait Bar`.
- Size signal: 9 total line(s), 7 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include for loops, explicit returns.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- The file is self-contained apart from the standard/core library items implied by the Rust code and the UI test harness.

## Integration Points
The test integrates with type checker expectation handling and diagnostic suggestion machinery. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.

## Test/Build Signals
- No explicit harness directives were found; default UI compile behavior applies.
- Expected diagnostic annotations found: 2 distinct annotation(s). Representative annotations: `ERROR the placeholder '_' is not allowed within types on item signatures for return types`; `ERROR this function takes 1 argument but 0 arguments were supplied`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
