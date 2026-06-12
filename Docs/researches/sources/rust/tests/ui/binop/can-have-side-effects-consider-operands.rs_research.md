# Research: sources/rust/tests/ui/binop/can-have-side-effects-consider-operands.rs

## Purpose

`sources/rust/tests/ui/binop/can-have-side-effects-consider-operands.rs` is a negative compiler UI case for binary/unary operator typing, overloading, evaluation order, and diagnostics, centered on can have side effects consider operands. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `drop_repeat_in_arm_body`, `calls_are_considered_side_effects`, `main`.
- attributes/features: `allow(unused)`.

## Control flow

The test is organized around entry through `main`, match arm selection. Representative calls or macros include `allow`, `drop_repeat_in_arm_body`, `drop`, `calls_are_considered_side_effects`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

standard library APIs.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.
- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift operator trait resolution or coercion changes can affect the expected type errors

## Test/build signals

compiletest directives: `check-pass`; inline expectations: ^ WARNING calls to `std::mem::drop` with a value that implements `Copy` does nothing.
