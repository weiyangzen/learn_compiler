# Research: sources/rust/tests/ui/binop/issue-3820.rs

## Purpose

`sources/rust/tests/ui/binop/issue-3820.rs` is a negative compiler UI case for binary/unary operator typing, overloading, evaluation order, and diagnostics, centered on issue 3820. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `mul`, `main`.
- structs: `Thing`.
- impls: `Thing`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `mul`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift operator trait resolution or coercion changes can affect the expected type errors

## Test/build signals

inline expectations: ERROR cannot multiply `Thing` by `{integer}`.
