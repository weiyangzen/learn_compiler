# Research: sources/rust/tests/ui/consts/const-extern-function.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const extern function`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `static f` is declared in `static f: extern "C" fn() = foopy;`.
- `static s` is declared in `static s: S = S { f: foopy };`.
- `struct S` is declared in `struct S {`.
- `fn main` is declared in `pub fn main() {`.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 2 static item(s).
- runtime assertions in `main` validate the successfully compiled value path.

## Dependencies
- uses macro invocation `assert!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `#![allow(non_upper_case_globals)]`; `#![allow(unpredictable_function_pointer_comparisons)]`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
