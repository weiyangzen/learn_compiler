# Research: sources/rust/tests/ui/moves/nested-loop-moved-value-wrong-continue.rs

## Purpose
This UI test exercises move analysis, borrow checking, and diagnostics through `nested-loop-moved-value-wrong-continue`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function foo`, `function main`.
- Notable language/library signals include vector macro use, String values.
- Size signal: 51 total line(s), 49 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include conditional branches, loop expressions, for loops, breaks, continues.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- The file is self-contained apart from the standard/core library items implied by the Rust code and the UI test harness.

## Integration Points
The test integrates with HIR lowering, capture analysis, move analysis, and borrow checker diagnostics. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.

## Test/Build Signals
- No explicit harness directives were found; default UI compile behavior applies.
- Expected diagnostic annotations found: 11 distinct annotation(s). Representative annotations: `NOTE this reinitialization might get skipped`; `NOTE move occurs because 'foo' has type 'String'`; `NOTE inside of this loop`; `NOTE`; `NOTE value moved here`; ...
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
