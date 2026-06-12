# Research: sources/rust/tests/ui/borrowck/alias-liveness/name-region.rs

## Purpose

`sources/rust/tests/ui/borrowck/alias-liveness/name-region.rs` is a negative compiler UI case for borrow-check liveness for aliases, opaque types, and higher-ranked lifetimes, centered on name region. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `test_alias`, `main`.
- traits: `AnotherTrait`.
- constants/statics: `T`.
- type aliases: `test`, `Ty2`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ^ ERROR the associated type `<T as AnotherTrait>::Ty2<'_>` may not live long enough.
