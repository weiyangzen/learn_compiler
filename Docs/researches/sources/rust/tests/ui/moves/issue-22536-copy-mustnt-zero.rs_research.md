# Research: sources/rust/tests/ui/moves/issue-22536-copy-mustnt-zero.rs

## Purpose
This UI test exercises move analysis, borrow checking, and diagnostics through `issue-22536-copy-mustnt-zero`. The leading in-file note says: Regression test for Issue #22536: If a type implements Copy, then. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function foo`, `function clone`, `function main`, `struct BufferHandle`, `enum Res`, `trait Resources`, `type alias implements`, `type alias Buffer`, `impl Copy for BufferHandle<R>`, `impl Clone for BufferHandle<R>`, `impl Resources for Res`.
- Notable language/library signals include equality assertions.
- Size signal: 29 total line(s), 23 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include for loops.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- The file is self-contained apart from the standard/core library items implied by the Rust code and the UI test harness.

## Integration Points
The test integrates with HIR lowering, capture analysis, move analysis, and borrow checker diagnostics. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.

## Test/Build Signals
- Harness directives present: `run-pass`.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `WARN method 'foo' is never used`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
