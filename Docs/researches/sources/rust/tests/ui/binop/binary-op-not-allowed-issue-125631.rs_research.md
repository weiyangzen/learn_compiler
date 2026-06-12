# Research: sources/rust/tests/ui/binop/binary-op-not-allowed-issue-125631.rs

## Purpose

`sources/rust/tests/ui/binop/binary-op-not-allowed-issue-125631.rs` is a negative compiler UI case for binary/unary operator typing, overloading, evaluation order, and diagnostics, centered on binary op not allowed issue 125631. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `main`.
- structs: `T1`, `T2`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `main`, `Error::new`, `type`, `thread::current`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `std::io::{Error, ErrorKind}`, `std::thread`; standard library APIs.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift operator trait resolution or coercion changes can affect the expected type errors

## Test/build signals

inline expectations: ^ERROR binary operation `==` cannot be applied to type.
