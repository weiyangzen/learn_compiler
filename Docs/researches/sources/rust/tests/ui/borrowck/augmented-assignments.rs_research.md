# Research: sources/rust/tests/ui/borrowck/augmented-assignments.rs

## Purpose

`sources/rust/tests/ui/borrowck/augmented-assignments.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on augmented assignments. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `add_assign`, `main`.
- structs: `Int`.
- impls: `AddAssign for Int`.
- attributes/features: `derive(Clone)`.

## Control flow

The test is organized around entry through `main`, compound assignment lowering. Representative calls or macros include `derive`, `Int`, `add_assign`, `unimplemented`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `std::ops::AddAssign`; standard library APIs.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: NOTE binding `x` declared here, ^ NOTE borrow of `x` occurs here, ^ ERROR cannot move out of `x` because it is borrowed, | NOTE move out of `x` occurs here, ^ HELP consider changing this to be mutable, | SUGGESTION mut, ERROR cannot borrow `y` as mutable, as it is not declared as mutable, | NOTE cannot borrow as mutable.
