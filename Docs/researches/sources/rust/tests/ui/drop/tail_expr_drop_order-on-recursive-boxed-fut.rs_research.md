# Research: sources/rust/tests/ui/drop/tail_expr_drop_order-on-recursive-boxed-fut.rs

## Purpose
This UI test validates destructor execution, drop order, panic behavior during drop, temporary lifetime changes, or compiler handling of `Drop` implementations. The file-specific focus is `tail_expr_drop_order-on-recursive-boxed-fut.rs` (tail expr drop order on recursive boxed fut).

## Important APIs/Data Structures
- Functions/methods: `test`, `main`.
- Attributes/directives in code: `#![deny]`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.

## Dependencies
- uses standard library APIs directly in the source.

## Integration Points
- Integrates MIR drop elaboration, borrow checking, destructor scheduling, panic/unwind paths, and compiletest runtime/diagnostic validation.
- Edition annotations make the result sensitive to edition-specific gates or lint defaults.

## Risks
- drop-order regressions are often subtle because MIR cleanup blocks, temporaries, and unwind paths interact.

## Test/Build Signals
- Compiletest directives visible in the source: `edition: 2021`, `check-pass`.
- A successful compile, expected compile failure, or lint emission is determined by the source directives and inline annotations.
- The source has 13 line(s), so review should focus on the local regression rather than broad project behavior.
