# Research: sources/rust/tests/ui/const_prop/const-prop-ice3.rs

## Purpose
This Rust UI test covers MIR constant propagation behavior for `const prop ice3`. It is scoped to `sources/rust/tests/ui/const_prop` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `struct A` is declared in `struct A<T: ?Sized>(T);`.
- `fn main` is declared in `fn main() {`.

## Control Flow
- contains `fn main` as the compiletest entry point.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.
- MIR const-prop optimizations must not turn a regression test into an ICE or miscompile.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass (ensure that const-prop is run)`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
