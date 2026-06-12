# Research: sources/rust/tests/ui/borrowck/borrowck-reborrow-from-mut.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-reborrow-from-mut.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck reborrow from mut. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `borrow_same_field_twice_mut_mut`, `borrow_same_field_twice_mut_imm`, `borrow_same_field_twice_imm_mut`, `borrow_same_field_twice_imm_imm`, `borrow_both_mut`, `borrow_both_mut_pattern`, `borrow_var_and_pattern`, `borrow_mut_and_base_imm`, `borrow_mut_and_base_mut`, `borrow_mut_and_base_mut2`, and 9 more.
- structs: `Foo`, `Bar`.

## Control flow

The test is organized around entry through `main`, match arm selection. Representative calls or macros include `borrow_same_field_twice_mut_mut`, `use_mut`, `borrow_same_field_twice_mut_imm`, `borrow_same_field_twice_imm_mut`, `use_imm`, `borrow_same_field_twice_imm_imm`, `borrow_both_mut`, `borrow_both_mut_pattern`, `borrow_var_and_pattern`, `borrow_mut_and_base_imm`, and 9 more. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR cannot borrow, ^ ERROR cannot borrow.
