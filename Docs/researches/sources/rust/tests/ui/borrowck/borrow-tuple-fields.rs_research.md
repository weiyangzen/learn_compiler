# Research: sources/rust/tests/ui/borrowck/borrow-tuple-fields.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrow-tuple-fields.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrow tuple fields. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `main`, `use_mut`, `use_ref`.
- structs: `Foo`, `Bar`.
- traits: `Fake`.
- impls: `Fake for T`.

## Control flow

The test is organized around entry through `main`, auto-deref or overloaded deref adjustment. Representative calls or macros include `Foo`, `Bar`, `main`, `Box::new`, `use_ref`, `use_mut`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR cannot move out of `x` because it is borrowed, ERROR cannot borrow `x.0` as mutable because it is also borrowed as, ERROR cannot borrow `x.0` as mutable more than once at a time.
