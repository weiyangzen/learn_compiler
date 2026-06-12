# Research: sources/rust/tests/ui/consts/inline_asm.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `inline_asm` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 8 lines and item counts of const: 1, fn: 1.

## Important APIs/data structures
- declares constant `_`
- declares function `main`
- imports `std::arch::asm`
- uses macro `asm!`

## Control flow
- unsafe operations inside const/static evaluation
- inline assembly restriction handling
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- compiletest directive `needs-asm-support`
- `use std::arch::asm;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 1 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve

## Test/build signals
- directives: `needs-asm-support`
- inline diagnostic annotations: `1`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
