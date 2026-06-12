# Research: sources/rust/tests/ui/borrowck/borrow-raw-address-of-mutability.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrow-raw-address-of-mutability.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrow raw address of mutability. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `mutable_address_of`, `mutable_address_of_closure`, `mutable_address_of_imm_closure`, `make_fn`, `mutable_address_of_fn_closure`, `mutable_address_of_fn_closure_move`, `main`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `mutable_address_of`, `mutable_address_of_closure`, `f`, `mutable_address_of_imm_closure`, `Fn`, `mutable_address_of_fn_closure`, `make_fn`, `mutable_address_of_fn_closure_move`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR cannot borrow.
