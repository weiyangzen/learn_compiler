# Research: sources/rust/tests/ui/mismatched_types/dont-point-return-on-E0308.rs

## Purpose
This UI test exercises type mismatch diagnostics and suggestions through `dont-point-return-on-E0308`. The leading in-file note says: Second note is the span of the underlined argument, I think.... It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function f`, `function main`.
- Size signal: 18 total line(s), 15 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include match expressions, question-mark propagation, async blocks/functions, closures.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Edition/test mode directives: `edition:2021`.

## Integration Points
The test integrates with type checker expectation handling and diagnostic suggestion machinery. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Edition-specific parsing or capture semantics are part of the contract.

## Test/Build Signals
- Harness directives present: `edition:2021`.
- Expected diagnostic annotations found: 5 distinct annotation(s). Representative annotations: `NOTE function defined here`; `ERROR mismatched types`; `NOTE arguments to this function are incorrect`; `NOTE expected '&()', found '()'`; `HELP consider borrowing here`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
