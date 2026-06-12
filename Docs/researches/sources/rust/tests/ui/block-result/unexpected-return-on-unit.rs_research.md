# Research: sources/rust/tests/ui/block-result/unexpected-return-on-unit.rs

## Purpose

`sources/rust/tests/ui/block-result/unexpected-return-on-unit.rs` is a negative compiler UI case for block expression result typing and diagnostics for unexpected values, centered on unexpected return on unit. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `foo`, `bar`, `main`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `tokeniser`, `foo`, `bar`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift

## Test/build signals

inline expectations: ERROR mismatched types.
