# Research: sources/rust/tests/ui/borrowck/array-slice-coercion-mismatch-15783.rs

## Purpose

`sources/rust/tests/ui/borrowck/array-slice-coercion-mismatch-15783.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on array slice coercion mismatch 15783. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `foo`, `main`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `foo`, `unwrap`, `first`, `len`, `main`, `assert_eq`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.
- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ^ ERROR mismatched types, | NOTE expected enum `Option<&[&str]>`, | NOTE found enum `Option<&[&str; 1]>`, | NOTE expected `Option<&[&str]>`, found `Option<&[&str; 1]>`; runtime assertions are present.
