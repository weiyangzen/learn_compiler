# Research: sources/rust/tests/ui/moves/moves-sru-moved-field.rs

## Purpose
This UI test exercises move analysis, borrow checking, and diagnostics through `moves-sru-moved-field`. The leading in-file note says: just copy implicitly copyable fields from 'f', no moves:. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function test0`, `function test1`, `function main`, `struct Foo`, `type alias Noncopyable`.
- Notable language/library signals include Box pointers.
- Size signal: 24 total line(s), 17 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control flow is minimal; the test relies mainly on item declarations, type relationships, or single-expression bodies.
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
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR use of moved value: 'f.moved'`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
