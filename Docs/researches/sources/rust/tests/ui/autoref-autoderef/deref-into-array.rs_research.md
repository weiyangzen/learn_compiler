# Research: sources/rust/tests/ui/autoref-autoderef/deref-into-array.rs

## Purpose

`sources/rust/tests/ui/autoref-autoderef/deref-into-array.rs` is a compile-pass regression for method receiver adjustment, auto-borrow, and deref candidate search, centered on deref into array. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `deref`, `main`.
- structs: `Test`.
- impls: `std::ops::Deref for Test<T>`.
- type aliases: `Target`.

## Control flow

The test is organized around entry through `main`, auto-deref or overloaded deref adjustment. Representative calls or macros include `deref`, `main`, `Test`, `len`, `println`. Successful compilation or the emitted diagnostics provide the result.

## Dependencies

standard library APIs.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

changes to method receiver adjustment, auto-borrow, and deref candidate search may alter this regression's acceptance criteria

## Test/build signals

compiletest directives: `check-pass`.
