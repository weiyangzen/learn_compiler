# Research: sources/rust/tests/ui/mir/static-by-value-dyn.rs

## Purpose
This UI test exercises MIR construction, validation, optimization, or codegen behavior through `static-by-value-dyn`. The leading in-file note says: ! Regression test for #121176. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function main`, `static STATIC_1`.
- Imported APIs/crates include `std::fmt::Debug`.
- Notable language/library signals include printing, trait objects.
- Size signal: 15 total line(s), 11 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include for loops, question-mark propagation.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Imports/crates referenced in source: `std::fmt::Debug`.

## Integration Points
The test integrates with MIR build/typeck/validation and, for codegen-oriented cases, the backend path exercised by UI tests. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.

## Test/Build Signals
- Harness directives present: `needs-rustc-debug-assertions`.
- Expected diagnostic annotations found: 2 distinct annotation(s). Representative annotations: `ERROR the size for values of type '(dyn Debug + Sync + 'static)' cannot be known`; `ERROR type '()' cannot be dereferenced`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
