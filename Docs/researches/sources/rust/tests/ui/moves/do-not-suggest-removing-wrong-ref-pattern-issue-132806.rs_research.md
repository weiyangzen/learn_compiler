# Research: sources/rust/tests/ui/moves/do-not-suggest-removing-wrong-ref-pattern-issue-132806.rs

## Purpose
This UI test exercises move analysis, borrow checking, and diagnostics through `do-not-suggest-removing-wrong-ref-pattern-issue-132806`. The leading in-file note says: ! diagnostic test for #132806: make sure the suggestion to bind by-reference in patterns doesn't. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function main`.
- Imported APIs/crates include `std::collections::HashMap`.
- Notable language/library signals include String values.
- Size signal: 11 total line(s), 8 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include for loops.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Imports/crates referenced in source: `std::collections::HashMap`.

## Integration Points
The test integrates with HIR lowering, capture analysis, move analysis, and borrow checker diagnostics. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.

## Test/Build Signals
- Harness directives present: `run-rustfix`.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR cannot move out of a shared reference`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
