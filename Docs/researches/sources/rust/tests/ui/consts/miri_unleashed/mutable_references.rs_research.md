# Research: sources/rust/tests/ui/consts/miri_unleashed/mutable_references.rs

## Purpose
This UI test targets extended CTFE/Miri behavior behind the unleash feature, using `mutable_references` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 112 lines and item counts of const: 12, fn: 1, static: 10, struct: 4.

## Important APIs/data structures
- declares `struct Foo`
- declares `struct Meh`
- declares `struct Synced`
- declares `struct SyncPtr`
- declares constant `BLUNT`
- declares constant `SUBTLE`
- declares constant `MUH`
- declares constant `SNEAKY`
- declares constant `POINTS_TO_MUTABLE`
- declares constant `POINTS_TO_MUTABLE2`
- declares constant `POINTS_TO_MUTABLE_INNER`
- declares constant `POINTS_TO_MUTABLE_INNER2`

## Control flow
- for-loop lowering in const contexts
- short-circuit boolean evaluation
- try/desugaring or question-mark propagation
- unsafe operations inside const/static evaluation
- interior mutability and Freeze/Sync checks
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[allow(static_mut_refs)]`
- compiletest directive `compile-flags: -Zunleash-the-miri-inside-of-you`
- compiletest directive `normalize-stderr: "(the raw bytes of the constant) \(size: [0-9]*, align: [0-9]*\)" -> "$1 (size: $$SIZE, align: $$ALIGN)"`
- compiletest directive `normalize-stderr: "([0-9a-f][0-9a-f] |╾─*ALLOC[0-9]+(\+[a-z0-9]+)?(<imm>)?─*╼ )+ *│.*" -> "HEX_DUMP"`
- `use std::cell::UnsafeCell;`
- `use std::sync::atomic::*;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 16 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve
- interior mutability and shared-static aliasing rules are involved

## Test/build signals
- directives: `compile-flags: -Zunleash-the-miri-inside-of-you`; `normalize-stderr: "(the raw bytes of the constant) \(size: [0-9]*, align: [0-9]*\)" -> "$1 (size: $$SIZE, align: $$ALIGN)"`; `normalize-stderr: "([0-9a-f][0-9a-f] |╾─*ALLOC[0-9]+(\+[a-z0-9]+)?(<imm>)?─*╼ )+ *│.*" -> "HEX_DUMP"`; `dont-require-annotations: NOTE`
- inline diagnostic annotations: `16`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
