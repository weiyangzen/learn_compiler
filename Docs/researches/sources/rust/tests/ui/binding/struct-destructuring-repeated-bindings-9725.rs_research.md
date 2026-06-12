# Research: sources/rust/tests/ui/binding/struct-destructuring-repeated-bindings-9725.rs

## Purpose

`sources/rust/tests/ui/binding/struct-destructuring-repeated-bindings-9725.rs` is a negative compiler UI case for pattern binding, match typing, destructuring, guards, and name resolution, centered on struct destructuring repeated bindings 9725. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `main`.
- structs: `A`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift pattern usefulness and binding-mode changes can silently change the scenario

## Test/build signals

inline expectations: ^ ERROR: identifier `foo` is bound more than once in the same pattern, ^^ ERROR: field `foo` bound multiple times.
