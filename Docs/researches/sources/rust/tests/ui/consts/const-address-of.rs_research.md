# Research: sources/rust/tests/ui/consts/const-address-of.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const address of`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking.

## Important APIs/Data Structures
- `const A` is declared in `const A: *const i32 = &raw const *&2;`.
- `static B` is declared in `static B: () = { &raw const *&2; };`.
- `static mut` is declared in `static mut C: *const i32 = &raw const *&2;`.
- `const D` is declared in `const D: () = { let x = 2; &raw const x; };`.
- `static E` is declared in `static E: () = { let x = 2; &raw const x; };`.
- `static mut` is declared in `static mut F: () = { let x = 2; &raw const x; };`.
- `fn const_ptr` is declared in `const fn const_ptr() {`.
- `fn main` is declared in `fn main() {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- defines 2 named const item(s).
- defines 4 static item(s).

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
