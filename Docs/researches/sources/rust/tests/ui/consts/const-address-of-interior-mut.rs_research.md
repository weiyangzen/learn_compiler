# Research: sources/rust/tests/ui/consts/const-address-of-interior-mut.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const address of interior mut`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking.

## Important APIs/Data Structures
- `const A` is declared in `const A: () = { let x = Cell::new(2); &raw const x; };`.
- `static B` is declared in `static B: () = { let x = Cell::new(2); &raw const x; };`.
- `static mut` is declared in `static mut C: () = { let x = Cell::new(2); &raw const x; };`.
- `fn foo` is declared in `const fn foo() {`.
- `fn main` is declared in `fn main() {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- defines 1 named const item(s).
- defines 2 static item(s).

## Dependencies
- `use std::cell::Cell;`

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@check-pass`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
