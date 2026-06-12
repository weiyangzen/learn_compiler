# Research: sources/rust/tests/ui/consts/const-size_of_val-align_of_val.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const size of val align of val`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution. It enables unstable feature gate(s): `layout_for_ptr`.

## Important APIs/Data Structures
- `struct Foo` is declared in `struct Foo(#[allow(dead_code)] u32);`.
- `struct Bar` is declared in `struct Bar {`.
- `union Ugh` is declared in `union Ugh {`.
- `const FOO` is declared in `const FOO: Foo = Foo(4);`.
- `const BAR` is declared in `const BAR: Bar = Bar { _x: 4, _y: 1, _z: 2 };`.
- `const UGH` is declared in `const UGH: Ugh = Ugh { _a: [0; 3] };`.
- `const SIZE_OF_FOO` is declared in `const SIZE_OF_FOO: usize = mem::size_of_val(&FOO);`.
- `const SIZE_OF_BAR` is declared in `const SIZE_OF_BAR: usize = mem::size_of_val(&BAR);`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 13 named const item(s).
- runtime assertions in `main` validate the successfully compiled value path.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- `use std::{mem, ptr};`
- uses macro invocation `assert_eq!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `#![feature(layout_for_ptr)]`; `#[derive(Clone, Copy)]`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
