# Research: sources/rust/tests/ui/borrowck/borrowck-lend-flow-loop.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-lend-flow-loop.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck lend flow loop. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `borrow`, `borrow_mut`, `cond`, `produce`, `inc`, `loop_overarching_alias_mut`, `block_overarching_alias_mut`, `loop_aliased_mut`, `while_aliased_mut`, `loop_aliased_mut_break`, and 5 more.

## Control flow

The test is organized around entry through `main`, panic path, iterator loop, while-loop condition/body typing, auto-deref or overloaded deref adjustment, compound assignment lowering. Representative calls or macros include `borrow`, `borrow_mut`, `cond`, `panic`, `inc`, `Box::new`, `loop_overarching_alias_mut`, `block_overarching_alias_mut`, `loop_aliased_mut`, `while_aliased_mut`, and 8 more. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift panic formatting and symbol names are target- and debug-info-sensitive borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR cannot borrow.
