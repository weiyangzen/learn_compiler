# Research: sources/rust/tests/ui/consts/const-mut-refs/const_mut_refs.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const mut refs`. It is scoped to `sources/rust/tests/ui/consts/const-mut-refs` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking.

## Important APIs/Data Structures
- `struct Foo` is declared in `struct Foo {`.
- `fn foo` is declared in `const fn foo() -> Foo {`.
- `impl` block exercises trait/type behavior through `impl Foo {`.
- `fn bar` is declared in `const fn bar(&mut self) -> usize {`.
- `fn baz` is declared in `const fn baz(foo: &mut Foo) -> usize {`.
- `fn bazz` is declared in `const fn bazz(foo: &mut Foo) -> usize {`.
- `static MUTABLE_REFERENCE_HOLDER` is declared in `static MUTABLE_REFERENCE_HOLDER: Mutex<&mut [u8]> = Mutex::new(&mut []);`.
- `static MUTABLE_REFERENCE_HOLDER2` is declared in `static MUTABLE_REFERENCE_HOLDER2: Mutex<&mut [u8]> = unsafe {`.
- Array length expressions and repeat syntax are central to the test data shape.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- defines 3 static item(s).
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- `use std::sync::Mutex;`
- uses macro invocation `addr_of_mut!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-pass`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
