# Research: sources/rust/tests/ui/drop/tail_expr_drop_order-on-coroutine-unwind.rs

## Purpose
This UI test validates destructor execution, drop order, panic behavior during drop, temporary lifetime changes, or compiler handling of `Drop` implementations. The file-specific focus is `tail_expr_drop_order-on-coroutine-unwind.rs` (tail expr drop order on coroutine unwind). It carries expected diagnostics such as `ERROR relative drop order changing in Rust 2024`, `WARNING this changes meaning in Rust 2024`.

## Important APIs/Data Structures
- Types/traits/unions: `Drop`.
- Functions/methods: `drop`, `func`, `retry_db`, `main`.
- Impl blocks of interest: `std::ops::Drop for Drop`.
- Attributes/directives in code: `#![deny]`.
- Expected diagnostics: `ERROR relative drop order changing in Rust 2024`, `WARNING this changes meaning in Rust 2024`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 2 diagnostic marker(s) identify where compilation must fail or warn.
- Pattern matching/conditional binding is part of the path under test, so binding modes and temporary scopes matter.

## Dependencies
- uses standard library APIs directly in the source.

## Integration Points
- Integrates MIR drop elaboration, borrow checking, destructor scheduling, panic/unwind paths, and compiletest runtime/diagnostic validation.
- Edition annotations make the result sensitive to edition-specific gates or lint defaults.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- drop-order regressions are often subtle because MIR cleanup blocks, temporaries, and unwind paths interact.

## Test/Build Signals
- Compiletest directives visible in the source: `edition: 2021`.
- Expected diagnostics are part of the pass condition: 2 marker(s) are present.
- The source has 28 line(s), so review should focus on the local regression rather than broad project behavior.
