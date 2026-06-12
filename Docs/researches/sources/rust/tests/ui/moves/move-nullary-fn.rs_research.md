# Research: sources/rust/tests/ui/moves/move-nullary-fn.rs

## Purpose
This UI test exercises move analysis, borrow checking, and diagnostics through `move-nullary-fn`. The leading in-file note says: Issue #922. It is primarily compile-pass coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function f2`, `function f`, `function main`.
- Notable language/library signals include where clauses.
- Size signal: 13 total line(s), 9 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include closures.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- The absence of inline error markers means the important flow signal is successful compilation, running, or stable MIR/debug output generation.

## Dependencies
- The file is self-contained apart from the standard/core library items implied by the Rust code and the UI test harness.

## Integration Points
The test integrates with HIR lowering, capture analysis, move analysis, and borrow checker diagnostics. Its observable contract is the UI harness comparison against pass/build output expectations, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Because this is a pass/build-style regression, the main risk is an internal compiler error, changed MIR/codegen behavior, or an accidentally introduced diagnostic.

## Test/Build Signals
- Harness directives present: `run-pass`.
- No inline diagnostic annotations were found, so success is inferred from compile/run/build directives or default pass expectations.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
