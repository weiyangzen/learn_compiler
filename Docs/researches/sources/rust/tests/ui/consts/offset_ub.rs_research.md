# Research: sources/rust/tests/ui/consts/offset_ub.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `offset_ub` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 27 lines and item counts of const: 12, fn: 1.

## Important APIs/data structures
- declares constant `BEFORE_START`
- declares constant `AFTER_END`
- declares constant `AFTER_ARRAY`
- declares constant `OVERFLOW`
- declares constant `UNDERFLOW`
- declares constant `OVERFLOW_ADDRESS_SPACE`
- declares constant `UNDERFLOW_ADDRESS_SPACE`
- declares constant `NEGATIVE_OFFSET`
- declares constant `ZERO_SIZED_ALLOC`
- declares constant `DANGLING`
- declares constant `UNDERFLOW_ABS`
- declares constant `NULL_OFFSET_ZERO`

## Control flow
- unsafe operations inside const/static evaluation
- pointer offset calculations
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- compiletest directive `ignore-parallel-frontend different alloc ids`
- compiletest directive `normalize-stderr: "0xf+" -> "0xf..f"`
- compiletest directive `normalize-stderr: "0x7f+" -> "0x7f..f"`
- compiletest directive `normalize-stderr: "\d+ bytes" -> "$$BYTES bytes"`
- `use std::ptr;`
- standard library APIs referenced via `std::...`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 11 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve
- validity/UB expectations are tightly coupled to interpreter rules

## Test/build signals
- directives: `ignore-parallel-frontend different alloc ids`; `normalize-stderr: "0xf+" -> "0xf..f"`; `normalize-stderr: "0x7f+" -> "0x7f..f"`; `normalize-stderr: "\d+ bytes" -> "$$BYTES bytes"`
- inline diagnostic annotations: `11`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
