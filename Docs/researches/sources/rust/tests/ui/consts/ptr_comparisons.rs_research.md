# Research: sources/rust/tests/ui/consts/ptr_comparisons.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `ptr_comparisons` to exercise successful checking/building around constants, statics, promotion, or const functions. It is a focused Rust source file with 205 lines and item counts of const: 5, fn: 5, impl: 2, static: 7, struct: 2, trait: 1.

## Important APIs/data structures
- declares `struct T`
- declares `struct AlignedZst`
- declares `trait Trait`
- declares constant `_`
- declares constant `FN_PTR`
- declares constant `ALIGNED_FN_PTR`
- declares constant `VTABLE_PTR_1`
- declares constant `VTABLE_PTR_2`
- declares static `A`
- declares static `B`
- declares static `MUT_STATIC`
- declares static `ZST`

## Control flow
- match expressions/pattern selection
- for-loop lowering in const contexts
- conditional evaluation and branch pruning
- unsafe operations inside const/static evaluation
- assertions evaluated at compile time or runtime
- bit reinterpretation and validity checking
- pointer offset calculations
- constant initializers force compile-time evaluation
- static initializers exercise allocation, lifetime, and validation rules

## Dependencies
- crate/item attribute `#[feature(const_raw_ptr_comparison)]`
- crate/item attribute `#[feature(fn_align)]`
- crate/item attribute `#[repr(align(2))]`
- crate/item attribute `#[rustc_align(2)]`
- crate/item attribute `#[allow(unused)]`
- compiletest directive `compile-flags: --crate-type=lib`
- compiletest directive `check-pass`
- compiletest directive `edition: 2024`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- unsafe code paths can change when CTFE validity or UB checks evolve
- feature-gated or revisioned behavior may shift with language stabilization
- validity/UB expectations are tightly coupled to interpreter rules
- interior mutability and shared-static aliasing rules are involved

## Test/build signals
- directives: `compile-flags: --crate-type=lib`; `check-pass`; `edition: 2024`
- inline diagnostic annotations: `0`
- expected to pass type checking without codegen/run
- research generation did not invoke `rustc` or compiletest for this file
