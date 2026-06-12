# Research: sources/rust/tests/ui/consts/miri_unleashed/const_refers_to_static.rs

## Purpose
This UI test targets extended CTFE/Miri behavior behind the unleash feature, using `const_refers_to_static` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 42 lines and item counts of const: 6, fn: 2, static: 5.

## Important APIs/data structures
- declares constant `MUTATE_INTERIOR_MUT`
- declares constant `READ_INTERIOR_MUT`
- declares constant `READ_MUT`
- declares constant `REF_INTERIOR_MUT`
- declares constant `REF_IMMUT`
- declares constant `READ_IMMUT`
- declares static `FOO`
- declares static `MUTABLE`
- declares static `MY_STATIC`
- declares function `foo`
- declares function `main`
- imports `std::sync::atomic::AtomicUsize`

## Control flow
- match expressions/pattern selection
- try/desugaring or question-mark propagation
- unsafe operations inside const/static evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- compiletest directive `compile-flags: -Zunleash-the-miri-inside-of-you`
- compiletest directive `normalize-stderr: "(the raw bytes of the constant) \(size: [0-9]*, align: [0-9]*\)" -> "$1 (size: $$SIZE, align: $$ALIGN)"`
- compiletest directive `normalize-stderr: "([0-9a-f][0-9a-f] |╾─*ALLOC[0-9]+(\+[a-z0-9]+)?(<imm>)?─*╼ )+ *│.*" -> "HEX_DUMP"`
- `use std::sync::atomic::AtomicUsize;`
- `use std::sync::atomic::Ordering;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 5 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve
- interior mutability and shared-static aliasing rules are involved

## Test/build signals
- directives: `compile-flags: -Zunleash-the-miri-inside-of-you`; `normalize-stderr: "(the raw bytes of the constant) \(size: [0-9]*, align: [0-9]*\)" -> "$1 (size: $$SIZE, align: $$ALIGN)"`; `normalize-stderr: "([0-9a-f][0-9a-f] |╾─*ALLOC[0-9]+(\+[a-z0-9]+)?(<imm>)?─*╼ )+ *│.*" -> "HEX_DUMP"`; `dont-require-annotations: NOTE`
- inline diagnostic annotations: `5`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
