# Research: sources/rust/tests/ui/block-result/block-must-not-have-result-while.rs

## Purpose

`sources/rust/tests/ui/block-result/block-must-not-have-result-while.rs` is a negative compiler UI case for block expression result typing and diagnostics for unexpected values, centered on block must not have result while. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `main`.

## Control flow

The test is organized around entry through `main`, while-loop condition/body typing. Representative calls or macros include `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.
- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift

## Test/build signals

inline expectations: WARN denote infinite loops with, ERROR mismatched types, | NOTE expected `()`, found `bool`.
