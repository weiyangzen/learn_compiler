# Research: sources/rust/tests/ui/borrowck/borrowck-move-out-from-array-match.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-move-out-from-array-match.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck move out from array match. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `array`, `move_out_from_begin_and_end`, `move_out_from_begin_field_and_end`, `move_out_from_begin_field_and_end_field`, `move_out_by_const_index_and_subslice`, `move_out_by_const_index_end_and_subslice`, `move_out_by_const_index_field_and_subslice`, `move_out_by_const_index_end_field_and_subslice`, `move_out_by_subslice_and_const_index_field`, `move_out_by_subslice_and_const_index_end_field`, and 2 more.

## Control flow

The test is organized around entry through `main`, match arm selection. Representative calls or macros include `array`, `Default::default`, `move_out_from_begin_and_end`, `move_out_from_begin_field_and_end`, `move_out_from_begin_field_and_end_field`, `move_out_by_const_index_and_subslice`, `move_out_by_const_index_end_and_subslice`, `move_out_by_const_index_field_and_subslice`, `move_out_by_const_index_end_field_and_subslice`, `move_out_by_subslice_and_const_index_field`, and 3 more. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR use of moved value, ERROR use of partially moved value, ^ ERROR use of partially moved value.
