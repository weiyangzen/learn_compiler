# Research: sources/rust/tests/ui/const_prop/apfloat-remainder-regression.rs

## Purpose
This Rust UI test covers MIR constant propagation behavior for `apfloat remainder regression`. It is scoped to `sources/rust/tests/ui/const_prop` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `fn f` is declared in `pub fn f() -> f64 {`.
- `fn g` is declared in `pub fn g() -> f64 {`.
- `fn main` is declared in `pub fn main() {`.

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
- Compiletest directives/annotations observed: `//@ run-pass`; `//@ compile-flags: -O -Zmir-opt-level=3 -Cno-prepopulate-passes`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
