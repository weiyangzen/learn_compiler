# Research: sources/rust/tests/ui/binop/false-binop-caused-by-missing-semi.rs

## Purpose

`sources/rust/tests/ui/binop/false-binop-caused-by-missing-semi.rs` is a negative compiler UI case for binary/unary operator typing, overloading, evaluation order, and diagnostics, centered on false binop caused by missing semi. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `foo`, `main`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `foo`, `main`, `println`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.
- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift operator trait resolution or coercion changes can affect the expected type errors

## Test/build signals

inline expectations: ERROR invalid left-hand side of assignment.
