# Research: sources/rust/tests/ui/borrowck/borrowck-for-loop-head-linkage.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-for-loop-head-linkage.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck for loop head linkage. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `main`.

## Control flow

The test is organized around entry through `main`, iterator loop. Representative calls or macros include `main`, `vec`, `capacity`, `extend`, `repeat`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `std::iter::repeat`; standard library APIs.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR cannot borrow.
