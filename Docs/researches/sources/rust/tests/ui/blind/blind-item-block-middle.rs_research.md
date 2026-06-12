# Research: sources/rust/tests/ui/blind/blind-item-block-middle.rs

## Purpose

`sources/rust/tests/ui/blind/blind-item-block-middle.rs` is a negative compiler UI case for name shadowing and block/item resolution interactions, centered on blind item block middle. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `main`.
- structs: `bar`.
- attributes/features: `allow(non_camel_case_types)`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `allow`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `foo::bar`.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift

## Test/build signals

inline expectations: ^ ERROR mismatched types.
