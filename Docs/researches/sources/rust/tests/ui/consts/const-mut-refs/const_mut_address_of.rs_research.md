# Research: sources/rust/tests/ui/consts/const-mut-refs/const_mut_address_of.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const mut address of`. It is scoped to `sources/rust/tests/ui/consts/const-mut-refs` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking.

## Important APIs/Data Structures
- `struct Foo` is declared in `struct Foo {`.
- `fn foo` is declared in `const fn foo() -> Foo {`.
- `impl` block exercises trait/type behavior through `impl Foo {`.
- `fn bar` is declared in `const fn bar(&mut self) -> *mut usize {`.
- `fn baz` is declared in `const fn baz(foo: &mut Foo)-> *mut usize {`.
- `const _` is declared in `const _: () = {`.
- `fn main` is declared in `fn main() {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- defines 1 named const item(s).

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-pass`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
