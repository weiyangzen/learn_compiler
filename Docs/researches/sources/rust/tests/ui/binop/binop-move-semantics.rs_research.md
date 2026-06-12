# Research: sources/rust/tests/ui/binop/binop-move-semantics.rs

## Purpose

`sources/rust/tests/ui/binop/binop-move-semantics.rs` is a negative compiler UI case for binary/unary operator typing, overloading, evaluation order, and diagnostics, centered on binop move semantics. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `double_move`, `move_then_borrow`, `move_borrowed`, `illegal_dereference`, `add`, `mut_plus_immut`, `immut_plus_mut`, `main`, `use_mut`, `use_imm`.
- structs: `Foo`.
- impls: `Add<`.
- type aliases: `Output`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `clone`, `use_mut`, `use_imm`, `add`, `mut_plus_immut`, `immut_plus_mut`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `std::ops::Add`; standard library APIs.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.
- inline `//~` annotations connect specific source spans to expected diagnostics.
- language-reference anchors: `expr.arith-logic.behavior`.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift operator trait resolution or coercion changes can affect the expected type errors

## Test/build signals

inline expectations: ERROR: use of moved value, ERROR: borrow of moved value, ERROR: cannot move out of `x` because it is borrowed, ERROR: cannot move out of `y` because it is borrowed, ERROR: cannot move, ERROR: cannot borrow `f` as immutable because it is also borrowed as mutable, ERROR: cannot borrow `f` as mutable because it is also borrowed as immutable.
