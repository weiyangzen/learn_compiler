# Research: sources/rust/tests/ui/consts/const-eval/double_check2.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `double check2`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking.

## Important APIs/Data Structures
- `enum Foo` is declared in `enum Foo {`.
- `enum Bar` is declared in `enum Bar {`.
- `union Union` is declared in `union Union {`.
- `static BAR` is declared in `static BAR: u8 = 5;`.
- `static FOO` is declared in `static FOO: (&Foo, &Bar) = unsafe {`.
- `static FOO2` is declared in `static FOO2: (&Foo, &Bar) = unsafe { (std::mem::transmute(&BAR), std::mem::transmute(&BAR)) };`.
- `fn main` is declared in `fn main() {}`.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 3 static item(s).
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-pass`; `#[repr(C)]`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
