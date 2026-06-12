# Research: sources/rust/tests/ui/consts/const_refs_to_static_fail.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `const_refs_to_static_fail` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 31 lines and item counts of const: 5, fn: 1, static: 3.

## Important APIs/data structures
- declares constant `C1`
- declares constant `C1_READ`
- declares constant `C2`
- declares constant `C2_READ`
- declares constant `BAD_PATTERN`
- declares static `S`
- declares static `S_MUT`
- declares function `main`
- imports `std::cell::SyncUnsafeCell`
- calls `SyncUnsafeCell::new`
- uses macro `assert!`
- uses macro `addr_of!`

## Control flow
- match expressions/pattern selection
- try/desugaring or question-mark propagation
- unsafe operations inside const/static evaluation
- assertions evaluated at compile time or runtime
- interior mutability and Freeze/Sync checks
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[feature(sync_unsafe_cell)]`
- compiletest directive `normalize-stderr: "(the raw bytes of the constant) \(size: [0-9]*, align: [0-9]*\)" -> "$1 (size: $$SIZE, align: $$ALIGN)"`
- compiletest directive `normalize-stderr: "([0-9a-f][0-9a-f] |╾─*ALLOC[0-9]+(\+[a-z0-9]+)?(<imm>)?─*╼ )+ *│.*" -> "HEX_DUMP"`
- `use std::cell::SyncUnsafeCell;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 3 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve
- feature-gated or revisioned behavior may shift with language stabilization
- interior mutability and shared-static aliasing rules are involved

## Test/build signals
- directives: `normalize-stderr: "(the raw bytes of the constant) \(size: [0-9]*, align: [0-9]*\)" -> "$1 (size: $$SIZE, align: $$ALIGN)"`; `normalize-stderr: "([0-9a-f][0-9a-f] |╾─*ALLOC[0-9]+(\+[a-z0-9]+)?(<imm>)?─*╼ )+ *│.*" -> "HEX_DUMP"`; `dont-require-annotations: NOTE`
- inline diagnostic annotations: `3`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
