# Research: sources/rust/tests/ui/const_prop/dont-propagate-generic-instance-2.rs

## Purpose
This Rust UI test covers MIR constant propagation behavior for `dont propagate generic instance 2`. It is scoped to `sources/rust/tests/ui/const_prop` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `trait Trait` is declared in `trait Trait {`.
- `fn foo` is declared in `fn foo(&self) -> &'static str;`.
- `impl` block exercises trait/type behavior through `impl<T: ?Sized> Trait for T {`.
- `fn foo` is declared in `fn foo(&self) -> &'static str {`.
- `fn bar` is declared in `fn bar<T: ?Sized>() -> fn(&T) -> &'static str {`.
- `const` item is declared in `const { Trait::foo as fn(&T) -> &'static str }`.
- `fn main` is declared in `fn main() {`.

## Control Flow
- contains `fn main` as the compiletest entry point.
- runtime assertions in `main` validate the successfully compiled value path.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- uses macro invocation `assert_eq!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- MIR const-prop optimizations must not turn a regression test into an ICE or miscompile.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
