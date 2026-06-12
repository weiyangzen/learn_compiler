# Research: sources/rust/tests/ui/binding/issue-53114-safety-checks.rs

## Purpose

`sources/rust/tests/ui/binding/issue-53114-safety-checks.rs` is a negative compiler UI case for pattern binding, match typing, destructuring, guards, and name resolution, centered on issue 53114 safety checks. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `let_wild_gets_unsafe_field`, `let_ascribe_gets_unsafe_field`, `match_unsafe_field_to_wild`, `main`.
- structs: `I`, `F`, `P`, `let`, `match`.
- constants/statics: `i8`, `u32`.
- attributes/features: `derive(Copy, Clone)`, `repr(packed)`.

## Control flow

The test is organized around entry through `main`, match arm selection. Representative calls or macros include `derive`, `I`, `F`, `repr`, `let_wild_gets_unsafe_field`, `let`, `let_ascribe_gets_unsafe_field`, `match_unsafe_field_to_wild`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift unsafe operations are deliberately present and must not hide the compiler behavior under test pattern usefulness and binding-mode changes can silently change the scenario

## Test/build signals

inline expectations: ERROR reference to field of packed struct, ERROR [E0133].
