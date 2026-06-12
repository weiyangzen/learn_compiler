# Research: sources/rust/tests/ui/const-generics/unsized_const_params/symbol_mangling_v0_str.rs

## Purpose
This Rust UI test covers const generics behavior for `symbol mangling v0 str`. It is scoped to `sources/rust/tests/ui/const-generics/unsized_const_params` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking. It enables unstable feature gate(s): `adt_const_params, unsized_const_params`.

## Important APIs/Data Structures
- `struct MyStr` is declared in `struct MyStr(str);`.
- `impl` block exercises trait/type behavior through `impl std::marker::ConstParamTy_ for MyStr {}`.
- `fn function_with_my_str` is declared in `fn function_with_my_str<const S: &'static MyStr>() -> &'static MyStr {`.
- `impl` block exercises trait/type behavior through `impl MyStr {`.
- `fn new` is declared in `const fn new(s: &'static str) -> &'static MyStr {`.
- `fn main` is declared in `pub fn main() {`.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.
- Const-generic inference, normalization, and parameter ordering changes can alter type-check results.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-pass`; `//@ compile-flags: -Csymbol-mangling-version=v0`; `#![allow(incomplete_features)]`; `#![feature(adt_const_params, unsized_const_params)]`; `#[derive(PartialEq, Eq)]`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
