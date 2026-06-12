# Research: sources/rust/tests/ui/mismatched_types/int-float-type-mismatch.rs

## Purpose
This UI test exercises type mismatch diagnostics and suggestions through `int-float-type-mismatch`. The leading in-file note says: ! Check that a type mismatch error is reported when trying. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function main`, `type alias mismatch`, `type alias of`.
- Size signal: 12 total line(s), 10 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include match expressions.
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
- Expected diagnostic annotations found: 4 distinct annotation(s). Representative annotations: `NOTE expected due to the type of this binding`; `NOTE expected due to this value`; `ERROR mismatched types`; `NOTE expected integer, found floating-point number`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
