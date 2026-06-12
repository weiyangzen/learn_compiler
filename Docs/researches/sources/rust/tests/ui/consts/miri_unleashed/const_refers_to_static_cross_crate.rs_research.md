# Research: sources/rust/tests/ui/consts/miri_unleashed/const_refers_to_static_cross_crate.rs

## Purpose
This UI test targets extended CTFE/Miri behavior behind the unleash feature, using `const_refers_to_static_cross_crate` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 71 lines and item counts of const: 4, fn: 5.

## Important APIs/data structures
- declares constant `SLICE_MUT`
- declares constant `U8_MUT`
- declares constant `U8_MUT2`
- declares constant `U8_MUT3`
- declares function `test`
- declares function `test2`
- declares function `test3`
- declares function `test4`
- declares function `main`
- uses macro `checking!`
- uses macro `panic!`
- uses macro `more!`

## Control flow
- match expressions/pattern selection
- for-loop lowering in const contexts
- try/desugaring or question-mark propagation
- unsafe operations inside const/static evaluation
- panic paths in compile-time evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[feature(half_open_range_patterns_in_slices)]`
- crate/item attribute `#[allow(static_mut_refs)]`
- compiletest directive `compile-flags: -Zunleash-the-miri-inside-of-you`
- compiletest directive `aux-build:static_cross_crate.rs`
- compiletest directive `normalize-stderr: "(the raw bytes of the constant) \(size: [0-9]*, align: [0-9]*\)" -> "$1 (size: $$SIZE, align: $$ALIGN)"`
- compiletest directive `normalize-stderr: "([0-9a-f][0-9a-f] |╾─*ALLOC[0-9]+(\+[a-z0-9]+)?(<imm>)?─*╼ )+ *│.*" -> "HEX_DUMP"`
- external crate `static_cross_crate`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.
- Auxiliary crate directives make this file a cross-crate test entry point.

## Risks
- diagnostic-sensitive test with 4 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve
- feature-gated or revisioned behavior may shift with language stabilization

## Test/build signals
- directives: `compile-flags: -Zunleash-the-miri-inside-of-you`; `aux-build:static_cross_crate.rs`; `normalize-stderr: "(the raw bytes of the constant) \(size: [0-9]*, align: [0-9]*\)" -> "$1 (size: $$SIZE, align: $$ALIGN)"`; `normalize-stderr: "([0-9a-f][0-9a-f] |╾─*ALLOC[0-9]+(\+[a-z0-9]+)?(<imm>)?─*╼ )+ *│.*" -> "HEX_DUMP"`
- inline diagnostic annotations: `4`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
