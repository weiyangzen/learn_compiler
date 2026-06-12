# Research: sources/rust/tests/ui/moves/use_of_moved_value_clone_suggestions.rs

## Purpose
This UI test exercises move analysis, borrow checking, and diagnostics through `use_of_moved_value_clone_suggestions`. The leading in-file note says: 'Rc' is not ever 'Copy', we should not suggest adding 'T: Copy' constraint. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function duplicate_rc`, `function main`.
- Size signal: 7 total line(s), 5 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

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
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR the type 'Rc' does not implement 'Copy'`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
