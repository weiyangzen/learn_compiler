# Research: sources/rust/tests/ui/borrowck/borrowck-box-sensitivity.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-box-sensitivity.rs` is a run-pass regression for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck box sensitivity. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `copy_after_move`, `move_after_move`, `borrow_after_move`, `move_after_borrow`, `copy_after_mut_borrow`, `move_after_mut_borrow`, `borrow_after_mut_borrow`, `mut_borrow_after_borrow`, `copy_after_move_nested`, `move_after_move_nested`, and 9 more.
- structs: `A`, `B`, `C`, `D`.

## Control flow

The test is organized around entry through `main`, auto-deref or overloaded deref adjustment. Representative calls or macros include `copy_after_move`, `Box::new`, `move_after_move`, `borrow_after_move`, `move_after_borrow`, `use_imm`, `copy_after_mut_borrow`, `use_mut`, `move_after_mut_borrow`, `borrow_after_mut_borrow`, and 10 more. Successful execution and assertions confirm the intended accepted behavior.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

runtime assertions must continue to exercise the intended compiler behavior instead of being optimized away borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

compiletest directives: `run-pass`.
