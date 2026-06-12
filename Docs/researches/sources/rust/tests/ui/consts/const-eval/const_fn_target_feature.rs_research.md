# Research: sources/rust/tests/ui/consts/const-eval/const_fn_target_feature.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `const fn target feature`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking.

## Important APIs/Data Structures
- `const A` is declared in `const A: () = unsafe { ssse3_fn() };`.
- `const B` is declared in `const B: () = unsafe { avx2_fn() };`.
- `fn ssse3_fn` is declared in `const unsafe fn ssse3_fn() {}`.
- `fn avx2_fn` is declared in `const unsafe fn avx2_fn() {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- defines 2 named const item(s).
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ only-x86_64`; `//@ compile-flags: -C target-cpu=x86-64 -C target-feature=+ssse3`; `//@ check-pass`; `#![crate_type = "lib"]`; `#[target_feature(enable = "ssse3")]`; `#[target_feature(enable = "avx2")]`.
