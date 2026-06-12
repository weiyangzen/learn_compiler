# Research: sources/rust/tests/ui/binding/ambiguity-item.rs

## Purpose

`sources/rust/tests/ui/binding/ambiguity-item.rs` is a negative compiler UI case for pattern binding, match typing, destructuring, guards, and name resolution, centered on ambiguity item. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `f`, `main`.

## Control flow

The test is organized around entry through `main`, match arm selection. Representative calls or macros include `error`, `f`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `m::*`, `n::*`.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift pattern usefulness and binding-mode changes can silently change the scenario

## Test/build signals

inline expectations: ERROR `f` is ambiguous.
