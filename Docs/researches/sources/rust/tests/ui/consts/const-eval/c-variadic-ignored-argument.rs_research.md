# Research: sources/rust/tests/ui/consts/const-eval/c-variadic-ignored-argument.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `c variadic ignored argument`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful build/codegen. It enables unstable feature gate(s): `c_variadic`, `const_c_variadic`, `const_destruct`.

## Important APIs/Data Structures
- `const unsafe` is declared in `const unsafe extern "C" fn read_n<const N: usize>(_: ...) {}`.
- `fn read_too_many` is declared in `unsafe fn read_too_many() {`.
- `const` item is declared in `const { read_n::<0>((), 1i32) }`.
- `fn read_as` is declared in `fn read_as<T>() -> () {}`.

## Control Flow
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ build-pass`; `//@ compile-flags: --emit=obj`; `#![feature(c_variadic)]`; `#![feature(const_c_variadic)]`; `#![feature(const_destruct)]`; `#![crate_type = "lib"]`.
- Runtime or const-time assertions provide additional behavioral signal.
