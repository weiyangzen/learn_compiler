# Research: sources/rust/tests/ui/missing/missing-macro-use.rs

## Purpose
This UI test exercises missing item/syntax diagnostics through `missing-macro-use`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function main`.
- Imported APIs/crates include `two_macros`.
- Size signal: 9 total line(s), 6 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control flow is minimal; the test relies mainly on item declarations, type relationships, or single-expression bodies.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Imports/crates referenced in source: `two_macros`.
- Auxiliary build directives: `aux-build:two_macros.rs`.

## Integration Points
The test integrates with parser, resolver, and diagnostic recovery for incomplete programs. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Auxiliary crate coupling means crate metadata, privacy, and cross-crate encoding changes can affect the result.

## Test/Build Signals
- Harness directives present: `aux-build:two_macros.rs`.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR cannot find macro 'macro_two' in this scope`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
