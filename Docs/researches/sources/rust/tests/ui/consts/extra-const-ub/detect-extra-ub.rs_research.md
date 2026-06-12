# Research: sources/rust/tests/ui/consts/extra-const-ub/detect-extra-ub.rs

## Purpose
This UI test targets extra undefined-behavior validation for constants, using `detect-extra-ub` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 105 lines and item counts of const: 12, enum: 4, fn: 2, struct: 2.

## Important APIs/data structures
- declares `enum E`
- declares `enum Never`
- declares `enum PtrSizedEnum`
- declares `enum UninhDiscriminant`
- declares `struct Packed`
- declares `struct Align`
- declares constant `INVALID_BOOL`
- declares constant `INVALID_PTR_IN_INT`
- declares constant `INVALID_PTR_IN_ENUM`
- declares constant `INVALID_SLICE_TO_USIZE_TRANSMUTE`
- declares constant `UNALIGNED_PTR`
- declares constant `MAYBE_NULL_FN_PTR`

## Control flow
- for-loop lowering in const contexts
- unsafe operations inside const/static evaluation
- bit reinterpretation and validity checking
- pointer offset calculations
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation

## Dependencies
- crate/item attribute `#[feature(never_type)]`
- crate/item attribute `#[allow(unnecessary_transmutes)]`
- crate/item attribute `#[derive(Clone, Copy)]`
- crate/item attribute `#[repr(usize)]`
- crate/item attribute `#[repr(C, packed)]`
- crate/item attribute `#[repr(C)]`
- compiletest directive `revisions: no_flag with_flag`
- `use std::mem::transmute;`
- `use std::ptr::addr_of;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- unsafe code paths can change when CTFE validity or UB checks evolve
- feature-gated or revisioned behavior may shift with language stabilization
- validity/UB expectations are tightly coupled to interpreter rules

## Test/build signals
- directives: `revisions: no_flag with_flag`; `[no_flag] check-pass`; `[with_flag] compile-flags: -Zextra-const-ub-checks`
- inline diagnostic annotations: `0`
- outcome is inferred from default UI harness conventions and file annotations
- research generation did not invoke `rustc` or compiletest for this file
