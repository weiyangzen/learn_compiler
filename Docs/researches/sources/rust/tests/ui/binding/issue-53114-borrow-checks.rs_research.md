# Research: sources/rust/tests/ui/binding/issue-53114-borrow-checks.rs

## Purpose

`sources/rust/tests/ui/binding/issue-53114-borrow-checks.rs` is a compile-pass regression for pattern binding, match typing, destructuring, guards, and name resolution, centered on issue 53114 borrow checks. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `let_wild_gets_moved_expr`, `match_moved_expr_to_wild`, `if_let_moved_expr_to_wild`, `let_wild_gets_borrowed_expr`, `match_borrowed_expr_to_wild`, `if_let_borrowed_expr_to_wild`, `main`.
- structs: `M`.
- attributes/features: `allow(irrefutable_let_patterns, dropping_references)`.

## Control flow

The test is organized around entry through `main`, match arm selection, conditional pattern binding through `if let`. Representative calls or macros include `allow`, `let_wild_gets_moved_expr`, `drop`, `let`, `match_moved_expr_to_wild`, `if_let_moved_expr_to_wild`, `let_wild_gets_borrowed_expr`, `match_borrowed_expr_to_wild`, `if_let_borrowed_expr_to_wild`, `main`. Successful compilation or the emitted diagnostics provide the result.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

unsafe operations are deliberately present and must not hide the compiler behavior under test pattern usefulness and binding-mode changes can silently change the scenario

## Test/build signals

compiletest directives: `check-pass`.
