# Research: sources/rust/tests/ui/moves/move-out-of-slice-2.rs

## Purpose
This UI test exercises move analysis, borrow checking, and diagnostics through `move-out-of-slice-2`. The leading in-file note says: '[C]' isn't 'Copy', even if 'C' is.. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function main`, `struct A`, `struct C`.
- Attributes visible in the source include `#![allow(unused)]`, `#[derive(Clone, Copy)]`.
- Notable language/library signals include Box pointers.
- Size signal: 31 total line(s), 27 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include match expressions, conditional branches, for loops.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- The file is self-contained apart from the standard/core library items implied by the Rust code and the UI test harness.

## Integration Points
The test integrates with HIR lowering, capture analysis, move analysis, and borrow checker diagnostics. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.

## Test/Build Signals
- No explicit harness directives were found; default UI compile behavior applies.
- Expected diagnostic annotations found: 2 distinct annotation(s). Representative annotations: `ERROR the size for values of type '[A]' cannot be known at compilation time [E0277]`; `ERROR the size for values of type '[C]' cannot be known at compilation time [E0277]`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
