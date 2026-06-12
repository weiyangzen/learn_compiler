# Research: sources/rust/tests/ui/binding/method-call-nonsensical-pattern-binding-7092.rs

## Purpose

`sources/rust/tests/ui/binding/method-call-nonsensical-pattern-binding-7092.rs` is a negative compiler UI case for pattern binding, match typing, destructuring, guards, and name resolution, centered on method call nonsensical pattern binding 7092. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `foo`, `main`.
- enums: `Whatever`.

## Control flow

The test is organized around entry through `main`, match arm selection. Representative calls or macros include `foo`, `access`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift pattern usefulness and binding-mode changes can silently change the scenario

## Test/build signals

inline expectations: NOTE this expression has type `Whatever`, ^ ERROR mismatched types, | NOTE expected `Whatever`, found `Option<_>`, | NOTE expected enum `Whatever`, | NOTE found enum `Option<_>`.
