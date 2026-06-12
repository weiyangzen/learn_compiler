# Research: sources/rust/tests/ui/missing/missing-items/missing-const-parameter.rs

## Purpose
This UI test exercises missing item/syntax diagnostics through `missing-const-parameter`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function func0`, `function func1`, `function func2`, `function main`, `struct Struct`, `struct Image`, `const N`, `const parameter`, `const R`, `impl Struct<`.
- Size signal: 25 total line(s), 18 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control flow is minimal; the test relies mainly on item declarations, type relationships, or single-expression bodies.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- The file is self-contained apart from the standard/core library items implied by the Rust code and the UI test harness.

## Integration Points
The test integrates with parser, resolver, and diagnostic recovery for incomplete programs. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.

## Test/Build Signals
- No explicit harness directives were found; default UI compile behavior applies.
- Expected diagnostic annotations found: 4 distinct annotation(s). Representative annotations: `ERROR cannot find value 'N' in this scope`; `HELP you might be missing a const parameter`; `ERROR cannot find value 'C' in this scope`; `HELP a const parameter with a similar name exists`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
