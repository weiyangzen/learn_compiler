# Research: sources/rust/tests/ui/consts/const-eval/const_fn_target_feature_wasm.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `const fn target feature wasm`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful build/codegen.

## Important APIs/Data Structures
- `const A` is declared in `const A: () = simd128_fn();`.
- `fn simd128_fn` is declared in `const fn simd128_fn() {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `const fn` definitions used by compile-time evaluation.
- defines 1 named const item(s).

## Dependencies
- uses macro invocation `compile_error!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ only-wasm32`; `//@ compile-flags:-C target-feature=-simd128`; `//@ build-pass`; `#![crate_type = "lib"]`; `#[cfg(target_feature = "simd128")]`; `#[target_feature(enable = "simd128")]`.
