# Research: sources/rust/tests/ui/borrowck/borrow-immutable-upvar-mutation.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrow-immutable-upvar-mutation.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrow immutable upvar mutation. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `set`, `to_fn`, `to_fn_mut`, `main`, `foo`.
- attributes/features: `feature(unboxed_closures, tuple_trait)`.

## Control flow

The test is organized around entry through `main`, auto-deref or overloaded deref adjustment, compound assignment lowering. Representative calls or macros include `feature`, `closures`, `set`, `main`, `to_fn`, `to_fn_mut`, `foo`, `Fn`, `Box::new`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

standard library APIs.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR cannot assign, ERROR cannot borrow, ^ ERROR cannot assign.
