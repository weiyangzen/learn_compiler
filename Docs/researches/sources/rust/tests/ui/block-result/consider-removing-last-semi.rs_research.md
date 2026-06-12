# Research: sources/rust/tests/ui/block-result/consider-removing-last-semi.rs

## Purpose

`sources/rust/tests/ui/block-result/consider-removing-last-semi.rs` is a negative compiler UI case for block expression result typing and diagnostics for unexpected values, centered on consider removing last semi. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `f`, `g`, `macro_tests`, `main`.
- macros: `mac`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `f`, `to_string`, `g`, `macro_tests`, `macro_rules`, `mac`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.
- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift

## Test/build signals

inline expectations: ERROR mismatched types.
