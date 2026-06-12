# Research: sources/rust/tests/ui/consts/const-eval/const_prop_errors.rs

## Purpose
This Rust UI test covers MIR constant propagation behavior for `const prop errors`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking.

## Important APIs/Data Structures
- `trait Foo` is declared in `pub trait Foo {`.
- `fn foo` is declared in `fn foo(self) -> u32;`.
- `impl` block exercises trait/type behavior through `impl<T> Foo for T {`.
- `fn foo` is declared in `fn foo(self) -> u32 {`.
- `fn bar` is declared in `fn bar<T>() { loop {} }`.
- `fn main` is declared in `fn main() {}`.

## Control Flow
- contains `fn main` as the compiletest entry point.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- MIR const-prop optimizations must not turn a regression test into an ICE or miscompile.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-pass`; `#![allow(function_casts_as_integer)]`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
