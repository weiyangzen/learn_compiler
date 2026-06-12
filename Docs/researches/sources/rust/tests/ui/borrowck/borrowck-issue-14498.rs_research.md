# Research: sources/rust/tests/ui/borrowck/borrowck-issue-14498.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-issue-14498.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck issue 14498. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `indirect_write_to_imm_box`, `borrow_in_var_from_var`, `borrow_in_var_from_var_via_imm_box`, `borrow_in_var_from_field`, `borrow_in_var_from_field_via_imm_box`, `borrow_in_field_from_var`, `borrow_in_field_from_var_via_imm_box`, `borrow_in_field_from_field`, `borrow_in_field_from_field_via_imm_box`, `main`.
- structs: `A`, `B`.

## Control flow

The test is organized around entry through `main`, while-loop condition/body typing, auto-deref or overloaded deref adjustment. Representative calls or macros include `borrowed`, `immutable`, `indirect_write_to_imm_box`, `Box::new`, `drop`, `borrow_in_var_from_var`, `borrow_in_var_from_var_via_imm_box`, `borrow_in_var_from_field`, `borrow_in_var_from_field_via_imm_box`, `borrow_in_field_from_var`, and 4 more. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR cannot assign to `***p`, ERROR cannot assign to `**y` because it is borrowed, ERROR cannot assign to `**y.a` because it is borrowed.
