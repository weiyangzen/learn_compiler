# Research: sources/rust/tests/ui/mir/validate/error-body.rs

## Purpose
This UI test exercises MIR construction, validation, optimization, or codegen behavior, MIR validator invariants through `error-body`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function _test`, `function main`.
- Size signal: 10 total line(s), 7 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include closures.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Compiler option dependencies: `compile-flags: -Zvalidate-mir`.

## Integration Points
The test integrates with MIR build/typeck/validation and, for codegen-oriented cases, the backend path exercised by UI tests. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Custom compiler flags make the test sensitive to phase ordering and option-specific behavior.

## Test/Build Signals
- Harness directives present: `compile-flags: -Zvalidate-mir`.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR cannot find function 'missing' in this scope`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
