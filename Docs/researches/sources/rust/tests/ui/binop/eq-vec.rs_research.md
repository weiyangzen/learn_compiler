# Research: sources/rust/tests/ui/binop/eq-vec.rs

## Purpose

`sources/rust/tests/ui/binop/eq-vec.rs` is a negative compiler UI case for binary/unary operator typing, overloading, evaluation order, and diagnostics, centered on eq vec. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `main`.
- enums: `Foo`.
- attributes/features: `derive(Debug)`, `derive(PartialEq)`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `main`, `derive`, `vec`, `assert_eq`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift operator trait resolution or coercion changes can affect the expected type errors

## Test/build signals

inline expectations: ^ HELP consider annotating `Foo` with `#[derive(PartialEq)]`, ^ ERROR binary operation `==` cannot be applied to type `Vec<Foo>`; runtime assertions are present.
