# Research: sources/rust/tests/ui/missing/missing-items/missing-type-parameter2.rs

## Purpose
This UI test exercises missing item/syntax diagnostics through `missing-type-parameter2`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function foo`, `function bar`, `function main`, `struct X`, `const N`, `const A`, `impl X<N>`.
- Notable language/library signals include where clauses.
- Size signal: 19 total line(s), 14 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include for loops.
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
- Expected diagnostic annotations found: 5 distinct annotation(s). Representative annotations: `ERROR cannot find const 'N' in this scope`; `ERROR unresolved item provided when a constant was expected`; `ERROR defaults for generic parameters are not allowed here`; `ERROR cannot find type 'T' in this scope`; `ERROR cannot find type 'A' in this scope`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
