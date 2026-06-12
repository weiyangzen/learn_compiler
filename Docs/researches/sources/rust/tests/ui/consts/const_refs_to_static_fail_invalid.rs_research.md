# Research: sources/rust/tests/ui/consts/const_refs_to_static_fail_invalid.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `const_refs_to_static_fail_invalid` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 47 lines and item counts of const: 3, fn: 4, static: 3.

## Important APIs/data structures
- declares constant `C`
- declares static `S`
- declares static `S_MUT`
- declares function `invalid`
- declares function `extern_`
- declares function `mutable`
- declares function `main`
- calls `std::mem::transmute`
- uses macro `value!`

## Control flow
- match expressions/pattern selection
- try/desugaring or question-mark propagation
- unsafe operations inside const/static evaluation
- bit reinterpretation and validity checking
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[allow(static_mut_refs)]`
- compiletest directive `normalize-stderr: "(the raw bytes of the constant) \(size: [0-9]*, align: [0-9]*\)" -> "$1 (size: $$SIZE, align: $$ALIGN)"`
- compiletest directive `normalize-stderr: "([0-9a-f][0-9a-f] |╾─*ALLOC[0-9]+(\+[a-z0-9]+)?(<imm>)?─*╼ )+ *│.*" -> "HEX_DUMP"`
- foreign `extern` block
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 3 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve
- validity/UB expectations are tightly coupled to interpreter rules
- interior mutability and shared-static aliasing rules are involved

## Test/build signals
- directives: `normalize-stderr: "(the raw bytes of the constant) \(size: [0-9]*, align: [0-9]*\)" -> "$1 (size: $$SIZE, align: $$ALIGN)"`; `normalize-stderr: "([0-9a-f][0-9a-f] |╾─*ALLOC[0-9]+(\+[a-z0-9]+)?(<imm>)?─*╼ )+ *│.*" -> "HEX_DUMP"`; `dont-require-annotations: NOTE`
- inline diagnostic annotations: `3`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
