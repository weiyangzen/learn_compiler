# Research: sources/rust/tests/ui/consts/const-eval/c-variadic-fail.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `c variadic fail`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics. It enables unstable feature gate(s): `c_variadic`, `const_c_variadic`, `const_clone`, `const_destruct`, `const_trait_impl`.

## Important APIs/Data Structures
- `const unsafe` is declared in `const unsafe extern "C" fn read_n<const N: usize>(mut ap: ...) {`.
- `fn read_too_many` is declared in `unsafe fn read_too_many() {`.
- `const` item is declared in `const { read_n::<0>() }`.
- `const` item is declared in `const { read_n::<0>(1) }`.
- `const` item is declared in `const { read_n::<1>() }`.
- `const` item is declared in `const { read_n::<2>(1) }`.
- `const unsafe` is declared in `const unsafe extern "C" fn read_as<T: core::ffi::VaArgSafe>(mut ap: ...) -> T {`.
- `fn read_cast_numeric` is declared in `unsafe fn read_cast_numeric() {`.
- Array length expressions and repeat syntax are central to the test data shape.

## Control Flow
- contains `fn main` as the compiletest entry point.
- runtime assertions in `main` validate the successfully compiled value path.
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- `use std::ffi::{VaList, c_char, c_void};`
- `use std::mem::MaybeUninit;`
- uses macro invocation `assert!`.
- uses macro invocation `cfg_select!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ build-fail`; `//@ ignore-parallel-frontend different alloc ids`; `#![feature(c_variadic)]`; `#![feature(const_c_variadic)]`; `#![feature(const_trait_impl)]`; `#![feature(const_destruct)]`; `#![feature(const_clone)]`; `//~^ ERROR more C-variadic arguments read than were passed`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
