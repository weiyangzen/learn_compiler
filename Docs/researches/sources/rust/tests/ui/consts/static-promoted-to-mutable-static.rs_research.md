# Research: sources/rust/tests/ui/consts/static-promoted-to-mutable-static.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `static-promoted-to-mutable-static` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 28 lines and item counts of fn: 1, static: 5, struct: 2.

## Important APIs/data structures
- declares `struct wl_interface`
- declares `struct Interface`
- declares static `wl_callback_interface`
- declares static `WL_CALLBACK_INTERFACE`
- declares static `WL_SURFACE_INTERFACE`
- declares static `LAZY_INIT`
- declares static `LAZY_INIT_REF`
- declares function `main`
- imports `std::sync::OnceLock`
- calls `OnceLock::new`

## Control flow
- unsafe operations inside const/static evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- static initializers exercise allocation, lifetime, and validation rules

## Dependencies
- crate/item attribute `#[allow(non_camel_case_types, non_upper_case_globals, static_mut_refs)]`
- compiletest directive `check-pass`
- `use std::sync::OnceLock;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- unsafe code paths can change when CTFE validity or UB checks evolve
- interior mutability and shared-static aliasing rules are involved

## Test/build signals
- directives: `check-pass`
- inline diagnostic annotations: `0`
- expected to pass type checking without codegen/run
- research generation did not invoke `rustc` or compiletest for this file
