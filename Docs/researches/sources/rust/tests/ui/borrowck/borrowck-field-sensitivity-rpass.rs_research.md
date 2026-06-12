# Research: sources/rust/tests/ui/borrowck/borrowck-field-sensitivity-rpass.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-field-sensitivity-rpass.rs` is a run-pass regression for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck field sensitivity rpass. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `move_after_copy`, `move_after_fu_copy`, `fu_move_after_copy`, `fu_move_after_fu_copy`, `copy_after_move`, `copy_after_fu_move`, `fu_copy_after_move`, `fu_copy_after_fu_move`, `borrow_after_move`, `borrow_after_fu_move`, and 23 more.
- structs: `A`, `B`.
- attributes/features: `allow(unused_mut)`, `allow(unused_variables)`, `allow(dropping_copy_types)`.

## Control flow

The test is organized around entry through `main`, auto-deref or overloaded deref adjustment. Representative calls or macros include `allow`, `move_after_copy`, `Box::new`, `drop`, `move_after_fu_copy`, `fu_move_after_copy`, `fu_move_after_fu_copy`, `copy_after_move`, `copy_after_fu_move`, `fu_copy_after_move`, and 26 more. Successful execution and assertions confirm the intended accepted behavior.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

runtime assertions must continue to exercise the intended compiler behavior instead of being optimized away borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

compiletest directives: `run-pass`.
