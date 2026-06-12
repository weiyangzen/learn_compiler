# Research: sources/rust/tests/ui/consts/const-eval/union-ub.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `union ub`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `union DummyUnion` is declared in `union DummyUnion {`.
- `enum Enum` is declared in `enum Enum {`.
- `union Foo` is declared in `union Foo {`.
- `union Bar` is declared in `union Bar {`.
- `const BAD_BOOL` is declared in `const BAD_BOOL: bool = unsafe { DummyUnion { u8: 42 }.bool };`.
- `const UNINIT_BOOL` is declared in `const UNINIT_BOOL: bool = unsafe { DummyUnion { unit: () }.bool };`.
- `const BAD_UNION` is declared in `const BAD_UNION: Foo = unsafe { Bar { u8: 42 }.foo };`.
- `fn main` is declared in `fn main() {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 3 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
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
- Compiletest directives/annotations observed: `//@ stderr-per-bitwidth`; `//@ dont-require-annotations: NOTE`; `//@ ignore-parallel-frontend different alloc ids`; `#[repr(C)]`; `#[derive(Copy, Clone)]`; `//~^ ERROR invalid value`; `//~^ ERROR uninitialized`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
