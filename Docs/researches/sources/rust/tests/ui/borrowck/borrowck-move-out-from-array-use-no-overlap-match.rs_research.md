# Research: sources/rust/tests/ui/borrowck/borrowck-move-out-from-array-use-no-overlap-match.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-move-out-from-array-use-no-overlap-match.rs` is a compile-pass regression for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck move out from array use no overlap match. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `array`, `move_out_from_begin_and_one_from_end`, `move_out_from_begin_field_and_end_field`, `move_out_by_const_index_and_subslice`, `move_out_by_const_index_end_and_subslice`, `move_out_by_const_index_field_and_subslice`, `move_out_by_const_index_end_field_and_subslice`, `move_out_by_const_subslice_and_index_field`, `move_out_by_const_subslice_and_end_index_field`, `move_out_by_subslice_and_subslice`, and 1 more.

## Control flow

The test is organized around entry through `main`, match arm selection, while-loop condition/body typing. Representative calls or macros include `array`, `Default::default`, `move_out_from_begin_and_one_from_end`, `move_out_from_begin_field_and_end_field`, `move_out_by_const_index_and_subslice`, `move_out_by_const_index_end_and_subslice`, `move_out_by_const_index_field_and_subslice`, `move_out_by_const_index_end_field_and_subslice`, `move_out_by_const_subslice_and_index_field`, `move_out_by_const_subslice_and_end_index_field`, and 2 more. Successful compilation or the emitted diagnostics provide the result.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

compiletest directives: `check-pass`.
