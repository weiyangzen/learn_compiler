# Research: sources/rust/tests/ui/binop/eq-arr.rs

## Purpose

`sources/rust/tests/ui/binop/eq-arr.rs` is a negative compiler UI case for binary/unary operator typing, overloading, evaluation order, and diagnostics, centered on eq arr. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `main`.
- structs: `X`.
- attributes/features: `derive(PartialEq)`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `main`, `derive`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift operator trait resolution or coercion changes can affect the expected type errors

## Test/build signals

inline expectations: ^ HELP consider annotating `X` with `#[derive(PartialEq)]`, ^ ERROR binary operation `==` cannot be applied to type `[X; 3]`.
