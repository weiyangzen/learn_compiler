# Research: sources/rust/tests/ui/drop/tail_expr_drop_order-on-thread-local.rs

## Purpose
This UI test validates destructor execution, drop order, panic behavior during drop, temporary lifetime changes, or compiler handling of `Drop` implementations. The file-specific focus is `tail_expr_drop_order-on-thread-local.rs` (tail expr drop order on thread local).

## Important APIs/Data Structures
- Types/traits/unions: `Global`, `Token`, `State`, `TokenMut`, `Target`.
- Functions/methods: `with_mut`, `borrow_mut`, `deref`, `deref_mut`, `drop`, `main`.
- Constants/statics: `static REENTRANCY_STATE`.
- Impl blocks of interest: `State<T>`, `Deref for TokenMut<'_, T>`, `DerefMut for TokenMut<'_, T>`, `Drop for TokenMut<'_, T>`.
- Feature gates: `thread_local`.
- Attributes/directives in code: `thread_local`, `#![deny]`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.

## Dependencies
- imports `std::marker::PhantomData`, `std::ops::{Deref, DerefMut}`.
- requires feature gates `thread_local`.
- uses standard library APIs directly in the source.

## Integration Points
- Integrates MIR drop elaboration, borrow checking, destructor scheduling, panic/unwind paths, and compiletest runtime/diagnostic validation.

## Risks
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- unsafe, raw-pointer, or extern setup must stay minimal so failures continue to reflect compiler behavior rather than accidental undefined behavior.
- drop-order regressions are often subtle because MIR cleanup blocks, temporaries, and unwind paths interact.

## Test/Build Signals
- Compiletest directives visible in the source: `check-pass`.
- A successful compile, expected compile failure, or lint emission is determined by the source directives and inline annotations.
- The source has 56 line(s), so review should focus on the local regression rather than broad project behavior.
