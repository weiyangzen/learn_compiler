# Research: sources/rust/tests/ui/borrowck/assign-op-invariance-lifetime.rs

## Purpose

`sources/rust/tests/ui/borrowck/assign-op-invariance-lifetime.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on assign op invariance lifetime. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `main`, `add_assign`, `panics`.
- structs: `Counter`.
- impls: `AddAssign for Counter<`.

## Control flow

The test is organized around entry through `main`, iterator loop, compound assignment lowering. Representative calls or macros include `main`, `panics`, `add_assign`, `into_iter`, `for_each`, `entry`, `or_insert`, `HashMap::new`, `vec`, `to_string`, and 3 more. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `std::collections::HashMap`, `std::ops::AddAssign`; standard library APIs.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift panic formatting and symbol names are target- and debug-info-sensitive borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ^ ERROR `line` does not live long enough.
