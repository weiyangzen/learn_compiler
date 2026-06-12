# Research: sources/rust/tests/ui/borrowck/borrowck-borrow-from-owned-ptr.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-borrow-from-owned-ptr.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck borrow from owned ptr. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `make_foo`, `borrow_same_field_twice_mut_mut`, `borrow_same_field_twice_mut_imm`, `borrow_same_field_twice_imm_mut`, `borrow_same_field_twice_imm_imm`, `borrow_both_fields_mut`, `borrow_both_mut_pattern`, `borrow_var_and_pattern`, `borrow_mut_and_base_imm`, `borrow_mut_and_base_mut`, and 8 more.
- structs: `Foo`, `Bar`.
- attributes/features: `derive(Copy, Clone)`.

## Control flow

The test is organized around entry through `main`, panic path, match arm selection, auto-deref or overloaded deref adjustment. Representative calls or macros include `derive`, `make_foo`, `panic`, `borrow_same_field_twice_mut_mut`, `borrow_same_field_twice_mut_imm`, `borrow_same_field_twice_imm_mut`, `borrow_same_field_twice_imm_imm`, `borrow_both_fields_mut`, `borrow_both_mut_pattern`, `borrow_var_and_pattern`, and 10 more. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift panic formatting and symbol names are target- and debug-info-sensitive borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR cannot borrow, ^ ERROR cannot borrow.
