# Research: sources/rust/tests/ui/borrowck/borrowck-local-borrow-with-panic-outlives-fn.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-local-borrow-with-panic-outlives-fn.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck local borrow with panic outlives fn. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `cplusplus_mode_exceptionally_unsafe`, `main`.
- constants/statics: `mut`.

## Control flow

The test is organized around entry through `main`, panic path. Representative calls or macros include `cplusplus_mode_exceptionally_unsafe`, `panic`, `pointer`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift panic formatting and symbol names are target- and debug-info-sensitive unsafe operations are deliberately present and must not hide the compiler behavior under test borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ^ ERROR `z.1` does not live long enough [E0597].
