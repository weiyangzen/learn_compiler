# Research: sources/rust/tests/ui/borrowck/bindings-after-at-or-patterns-slice-patterns-box-patterns.rs

## Purpose

`sources/rust/tests/ui/borrowck/bindings-after-at-or-patterns-slice-patterns-box-patterns.rs` is a negative compiler UI case for pattern binding, match typing, destructuring, guards, and name resolution, centered on bindings after at or patterns slice patterns box patterns. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `bindings_after_at_slice_patterns_move_binding`, `bindings_after_at_slice_patterns_borrows_binding_mut`, `bindings_after_at_slice_patterns_borrows_slice_mut1`, `bindings_after_at_slice_patterns_borrows_slice_mut2`, `bindings_after_at_slice_patterns_borrows_both`, `bindings_after_at_or_patterns_move`, `bindings_after_at_or_patterns_borrows`, `bindings_after_at_or_patterns_borrows_mut`, `bindings_after_at_box_patterns_borrows_both`, `bindings_after_at_box_patterns_borrows_mut`, and 8 more.
- enums: `Test`.
- attributes/features: `feature(box_patterns)`.

## Control flow

The test is organized around entry through `main`, match arm selection, auto-deref or overloaded deref adjustment. Representative calls or macros include `feature`, `bindings_after_at_slice_patterns_move_binding`, `bindings_after_at_slice_patterns_borrows_binding_mut`, `drop`, `bindings_after_at_slice_patterns_borrows_slice_mut1`, `bindings_after_at_slice_patterns_borrows_slice_mut2`, `bindings_after_at_slice_patterns_borrows_both`, `bindings_after_at_or_patterns_move`, `bindings_after_at_or_patterns_borrows`, `bindings_after_at_or_patterns_borrows_mut`, and 10 more. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic pattern usefulness and binding-mode changes can silently change the scenario

## Test/build signals

inline expectations: ^ ERROR borrow of moved value, ^ ERROR cannot borrow.
