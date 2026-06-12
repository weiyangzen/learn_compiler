# Research: sources/rust/tests/ui/mir/unsized-extern-static.rs

## Purpose
This UI test exercises MIR construction, validation, optimization, or codegen behavior through `unsized-extern-static`. The leading in-file note says: ! Regression test for #129109. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function main`, `static symbol`.
- Notable language/library signals include printing.
- Size signal: 14 total line(s), 11 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include for loops, unsafe blocks or items.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Compiler option dependencies: `compile-flags: -Zmir-enable-passes=+GVN -Zvalidate-mir`.

## Integration Points
The test integrates with MIR build/typeck/validation and, for codegen-oriented cases, the backend path exercised by UI tests. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Custom compiler flags make the test sensitive to phase ordering and option-specific behavior.
- Unstable features or unsafe constructs are present, so validation may depend on nightly-only language behavior.

## Test/Build Signals
- Harness directives present: `compile-flags: -Zmir-enable-passes=+GVN -Zvalidate-mir`.
- Expected diagnostic annotations found: 2 distinct annotation(s). Representative annotations: `ERROR the size for values of type '[i8]'`; `ERROR argument never used`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
