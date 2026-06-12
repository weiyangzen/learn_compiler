# Research: sources/rust/tests/ui/borrowck/borrowck-loan-blocks-move-cc.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-loan-blocks-move-cc.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck loan blocks move cc. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `borrow`, `box_imm`, `box_imm_explicit`, `main`, `use_mut`, `use_ref`.
- traits: `Fake`.
- impls: `Fake for T`.

## Control flow

The test is organized around entry through `main`, auto-deref or overloaded deref adjustment. Representative calls or macros include `FnOnce`, `f`, `box_imm`, `Box::new`, `thread::spawn`, `println`, `use_ref`, `box_imm_explicit`, `main`, `use_mut`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `std::thread`; standard library APIs.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ^ ERROR cannot move out of `v` because it is borrowed, ^ ERROR cannot move.
