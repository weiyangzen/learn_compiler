# Research: sources/rust/tests/ui/binding/fn-arg-incomplete-pattern-drop-order.rs

## Purpose

`sources/rust/tests/ui/binding/fn-arg-incomplete-pattern-drop-order.rs` is a run-pass regression for pattern binding, match typing, destructuring, guards, and name resolution, centered on fn arg incomplete pattern drop order. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `record_drop`, `drop`, `bindings_in_params`, `bindings_with_let`, `test_drop_order`, `main`.
- structs: `LogDrop`, `Context`.
- impls: `Context<`, `Drop for LogDrop<`.
- attributes/features: `derive(Copy, Clone)`.

## Control flow

The test is organized around entry through `main`, panic path, drop/destructor sequencing. Representative calls or macros include `derive`, `record_drop`, `borrow_mut`, `push`, `panic`, `drop`, `bindings_in_params`, `bindings_with_let`, `let`, `test_drop_order`, and 13 more. Successful execution and assertions confirm the intended accepted behavior.

## Dependencies

imports `std::{panic, cell::RefCell}`; standard library APIs.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

runtime assertions must continue to exercise the intended compiler behavior instead of being optimized away platform and harness directives are part of the test contract panic formatting and symbol names are target- and debug-info-sensitive pattern usefulness and binding-mode changes can silently change the scenario

## Test/build signals

compiletest directives: `run-pass`, `needs-unwind`; runtime assertions are present.
