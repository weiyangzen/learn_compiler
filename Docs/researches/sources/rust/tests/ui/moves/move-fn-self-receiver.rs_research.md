# Research: sources/rust/tests/ui/moves/move-fn-self-receiver.rs

## Purpose
This UI test exercises move analysis, borrow checking, and diagnostics through `move-fn-self-receiver`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function add`, `function use_self`, `function use_box_self`, `function use_pin_box_self`, `function use_rc_self`, `function use_mut_self`, `function custom_into_iter`, `function move_out`, `function main`, `struct Foo`, `struct Container`, `type alias Output`, `impl Add for Foo`, `impl Foo`, `impl Container`, `impl Iterator<Item = bool>`.
- Imported APIs/crates include `std::pin::Pin`, `std::rc::Rc`, `std::ops::Add`.
- Notable language/library signals include vector macro use, Box pointers, Pin API.
- Size signal: 80 total line(s), 61 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include loop expressions, for loops.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Imports/crates referenced in source: `std::pin::Pin`; `std::rc::Rc`; `std::ops::Add`.

## Integration Points
The test integrates with HIR lowering, capture analysis, move analysis, and borrow checker diagnostics. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.

## Test/Build Signals
- No explicit harness directives were found; default UI compile behavior applies.
- Expected diagnostic annotations found: 3 distinct annotation(s). Representative annotations: `ERROR use of moved`; `ERROR cannot move out`; `ERROR the type 'Rc' does not implement 'Copy'`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
