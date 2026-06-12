# Research: sources/rust/tests/ui/binop/binop-consume-args.rs

## Purpose

`sources/rust/tests/ui/binop/binop-consume-args.rs` is a negative compiler UI case for binary/unary operator typing, overloading, evaluation order, and diagnostics, centered on binop consume args. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `add`, `sub`, `mul`, `div`, `rem`, `bitand`, `bitor`, `bitxor`, `shl`, `shr`, and 1 more.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `drop`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `std::ops::{Add, Sub, Mul, Div, Rem, BitAnd, BitXor, BitOr, Shl, Shr}`; standard library APIs.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.
- inline `//~` annotations connect specific source spans to expected diagnostics.
- language-reference anchors: `expr.arith-logic.behavior`.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift operator trait resolution or coercion changes can affect the expected type errors

## Test/build signals

inline expectations: ERROR use of moved value: `lhs`, ERROR use of moved value: `rhs`.
