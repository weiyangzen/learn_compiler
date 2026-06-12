# Research: sources/rust/tests/ui/moves/moves-based-on-type-distribute-copy-over-paren.rs

## Purpose
This UI test exercises move analysis, borrow checking, and diagnostics through `moves-based-on-type-distribute-copy-over-paren`. The leading in-file note says: Tests that references to move-by-default values trigger moves when. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function touch`, `function f00`, `function f05`, `function f10`, `function f20`, `function f30`, `function f40`, `function main`, `struct Foo`.
- Notable language/library signals include String values.
- Size signal: 50 total line(s), 41 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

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
- Expected diagnostic annotations found: 4 distinct annotation(s). Representative annotations: `NOTE move occurs because 'x' has type 'String'`; `NOTE value moved here`; `ERROR borrow of moved value: 'x'`; `NOTE value borrowed here after move`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
