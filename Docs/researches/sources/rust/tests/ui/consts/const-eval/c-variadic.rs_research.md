# Research: sources/rust/tests/ui/consts/const-eval/c-variadic.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `c variadic`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution. It enables unstable feature gate(s): `c_variadic`, `const_c_variadic`, `const_cmp`, `const_destruct`, `const_trait_impl`.

## Important APIs/Data Structures
- `fn ignores_arguments` is declared in `fn ignores_arguments() {`.
- `const unsafe` is declared in `const unsafe extern "C" fn variadic(_: ...) {}`.
- `const` item is declared in `const {`.
- `fn echo` is declared in `fn echo() {`.
- `const unsafe` is declared in `const unsafe extern "C" fn variadic(mut ap: ...) -> i32 {`.
- `fn forward_by_val` is declared in `fn forward_by_val() {`.
- `fn helper` is declared in `const unsafe fn helper(mut ap: VaList) -> i32 {`.
- `const unsafe` is declared in `const unsafe extern "C" fn variadic(ap: ...) -> i32 {`.

## Control Flow
- contains `fn main` as the compiletest entry point.
- runtime assertions in `main` validate the successfully compiled value path.
- panic paths exercise const-eval or diagnostic behavior.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.
- match expressions test pattern, discriminant, or value selection behavior.

## Dependencies
- `use std::ffi::*;`
- uses macro invocation `assert!`.
- uses macro invocation `assert_eq!`.
- uses macro invocation `continue_if!`.
- uses macro invocation `macro_rules!`.
- uses macro invocation `panic!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ edition: 2021`; `//@ run-pass`; `//@ ignore-backends: gcc`; `#![feature(c_variadic)]`; `#![feature(const_c_variadic)]`; `#![feature(const_destruct)]`; `#![feature(const_cmp)]`; `#![feature(const_trait_impl)]`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
