# Research: sources/rust/tests/ui/consts/const_refs_to_static-ice-121413.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `const_refs_to_static-ice-121413` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 18 lines and item counts of const: 1, fn: 1, static: 1.

## Important APIs/data structures
- declares constant `REF_INTERIOR_MUT`
- declares static `FOO`
- declares function `main`
- calls `AtomicUsize::new`

## Control flow
- for-loop lowering in const contexts
- conditional evaluation and branch pruning
- unsafe operations inside const/static evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- compiletest directive `edition:2015`
- compiletest directive `compile-flags: -Zextra-const-ub-checks`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 7 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve

## Test/build signals
- directives: `edition:2015`; `compile-flags: -Zextra-const-ub-checks`
- inline diagnostic annotations: `7`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
