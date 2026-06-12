# Research: sources/rust/tests/ui/consts/const_in_pattern/arrays-and-slices.rs

## Purpose
This UI test targets constant pattern structural matching and equality requirements, using `arrays-and-slices` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 53 lines and item counts of const: 4, fn: 3, struct: 1.

## Important APIs/data structures
- declares `struct SomeStruct`
- declares constant `BSTR_SIZED`
- declares constant `BSTR_UNSIZED`
- declares constant `STRUCT_SIZED`
- declares constant `STRUCT_UNSIZED`
- declares function `type_mismatches`
- declares function `invalid_patterns`
- declares function `main`

## Control flow
- match expressions/pattern selection
- for-loop lowering in const contexts
- try/desugaring or question-mark propagation
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[derive(PartialEq, Eq)]`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 5 inline expected-error annotations
- validity/UB expectations are tightly coupled to interpreter rules
- structural-match and equality derivation rules are a key compatibility surface

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `5`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
